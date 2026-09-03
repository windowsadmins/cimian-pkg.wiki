# Architecture

cimipkg is a single-assembly .NET console application. `Program` parses the
command line and hands off to `PackageBuilder`, which orchestrates one of three
format builders. Everything else is a service with one job.

## Components

| Type | Responsibility |
|---|---|
| `Program` | Command-line surface, logging setup, exit code |
| `PackageBuilder` | Orchestration: verify, clean, read manifest, load env, substitute, dispatch to a format builder, optionally wrap for Intune, optionally prompt for import |
| `MsiBuilder` | Builds the MSI database through the DTF API, plans and embeds cabinets, writes the script custom actions |
| `ChocolateyGenerator` | Generates `chocolateyInstall.ps1`, `chocolateyBeforeModify.ps1`, `chocolateyUninstall.ps1` and the `.nuspec` |
| `ScriptProcessor` | Placeholder substitution in scripts, hook discovery and ordering, script combination, safe PowerShell header injection |
| `PowerShellSyntax` | Pack-time parse validation of combined scripts using the real PowerShell parser |
| `CodeSigner` | signtool discovery and invocation, certificate store lookup, package signature block |
| `VersionParser` | Classifies and normalizes a version string per output format |
| `MsiVersionConverter` | Converts a version to the MSI three-field form |
| `UpgradeCodeGenerator` | UUIDv5 derivation of `UpgradeCode` and `ComponentId`; random `ProductCode` |
| `MsiPropertyReader` | Reads metadata back off a built MSI |
| `MsiReceiptManager` | Reads and writes install receipts under `%ProgramData%` |
| `ImportPrompter` | The post-build `cimiimport` prompt, with its TTY check and timeout |
| `ZipArchiveHelper` | Zip archive support for the deprecated `.pkg` format |

`BuildInfo`, `ProductInfo`, `PackageSignature`, `MsiMetadata` and `MsiReceipt`
are the model types.

## Build pipeline

```mermaid
flowchart TD
    A[cimipkg my-package] --> B[Verify build-info.yaml exists]
    B --> C[Delete and recreate build/]
    C --> D[Deserialize build-info.yaml]
    D --> E{name and identifier<br/>non-empty?}
    E -->|no| X[Exit 1]
    E -->|yes| F[Load .env plus CIMIPKG_* env vars]
    F --> G[Expand placeholders in manifest fields]
    G --> H[Apply CLI signing overrides]
    H --> I[Detect payload files]
    I --> J[Parse and normalize version]
    J --> K{Output format}
    K -->|msi| L[MsiBuilder]
    K -->|nupkg| M[ChocolateyGenerator + nuget pack]
    K -->|pkg| N[ZipArchiveHelper]
    L --> O{--intunewin?}
    M --> O
    N --> O
    O -->|yes| P[IntuneWinAppUtil]
    O -->|no| Q[Post-build import prompt]
    P --> Q
    Q --> R[Exit 0]
```

Order matters in two places. The `.env` file is loaded **before** manifest
substitution, so a `${...}` in `signing_thumbprint` can resolve from it. CLI
signing overrides are applied **after** substitution, so they always win.

## MSI construction

```mermaid
flowchart TD
    A[Convert version to MSI three-field form] --> B[Generate ProductCode - random]
    B --> C[Resolve UpgradeCode - UUIDv5 of identifier, or explicit]
    C --> D[Parse supersedes GUIDs]
    D --> E[Create the MSI database and tables]
    E --> F[Write Property rows]
    F --> G[Write Directory table]
    G --> H[Write Upgrade table]
    H --> I{Payload files?}
    I -->|yes| J[Plan cabinet segments]
    J --> K[Write Media, Feature, Component, File rows]
    I -->|no| L[Write empty feature and registry marker]
    K --> M[Write install execute sequence]
    L --> M
    M --> N[Write launch conditions]
    N --> O{Scripts present?}
    O -->|yes| P[Combine, substitute, inject header, sign, validate, embed as VBScript]
    O -->|no| Q[Commit database]
    P --> Q
    Q --> R[Write summary information stream]
    R --> S[makecab per segment, embed each as a stream]
    S --> T[Sign the MSI]
```

The cabinet plan is computed once, inside the database scope, and consumed by
two separate passes — the table writer and the stream embedder. They must agree
on file-to-cabinet placement and sequence numbers, so they share the plan rather
than re-deriving it.

Streams are embedded after the database is committed, in a second open in
`Direct` mode, because a stream write is not part of the table transaction.

## Install-time pipeline

What happens on the endpoint when the MSI runs:

```mermaid
flowchart TD
    A[msiexec /i package.msi] --> B[AppSearch - probe CBS RebootPending]
    B --> C{REBOOTPENDING set?}
    C -->|yes| D[LaunchConditions aborts with a reboot message]
    C -->|no| E[FindRelatedProducts - populate PREVIOUSVERSIONSINSTALLED]
    E --> F[Costing]
    F --> G[CimianPreinstall - immediate VBScript]
    G --> H[InstallValidate]
    H --> I[InstallInitialize]
    I --> J[RemoveExistingProducts - retire older builds]
    J --> K[InstallFiles - extract CAB to INSTALLDIR]
    K --> L[RegisterProduct]
    L --> M[SetCimianPostinstallData - marshal CustomActionData]
    M --> N[CimianPostinstall - deferred, LocalSystem]
    N --> O[InstallFinalize]
```

Each script custom action does the same five things:

1. Read `INSTALLDIR`, `REMOVE`, `ProductVersion` and `ProductName` — from the
   session for the immediate action, from `CustomActionData` for the deferred
   ones.
2. Export `CIMIAN_INSTALLDIR`, `CIMIAN_PHASE` and `CIMIAN_VERSION` into the
   process environment.
3. Resolve the PowerShell runtime, preferring `pwsh` 7 where installed.
4. Decode the embedded base64 script to `%TEMP%\cimian-<Action>-<ticks>.ps1` and
   run it through `cmd.exe` with stdout and stderr redirected to a sidecar log.
5. Echo up to 200 log lines into the MSI session log, copy the full log into the
   per-package log directory, delete the temp files, and raise an error if the
   script exited non-zero during an install.

## State on disk

### On the build host

| Path | Written by | Lifetime |
|---|---|---|
| `<project>\build\` | Every build | Deleted and recreated at the start of each build |
| `<project>\tools\` | `--nupkg` builds | Created and deleted within the build |
| `<project>\<identifier>.nuspec` | `--nupkg` builds | Deleted after `nuget pack` |
| `%TEMP%\cimipkg_cab_<guid>\` | MSI builds with payload | Deleted after cabinets are embedded |
| `%TEMP%\cimipkg-sign-<guid>.ps1` | Script signing | Deleted after the signature is read back |
| `%TEMP%\cimipkg-validate-<guid>.ps1` | Syntax validation | Deleted after validation |
| `%TEMP%\cimipkg_pkg_<guid>\`, `%TEMP%\cimipkg_resign_<guid>\` | `.pkg` builds | Deleted after the archive is written |
| `%TEMP%\intunewin_<guid>\` | `--intunewin` | Deleted after wrapping |

cimipkg writes nothing outside the project directory and `%TEMP%`. No registry
keys, no `%ProgramData%` state, no user configuration file.

### On the endpoint, after installing a cimipkg MSI

| Path | Contents |
|---|---|
| `<install_location>` | The payload tree, for copy-type packages |
| `%TEMP%\p_<guid>` | The staged payload, for installer-type packages |
| `%ProgramData%\ManagedInstalls\logs\packages\<ProductName>\` | `preinstall.log`, `postinstall.log`, `uninstall.log` |
| `%ProgramData%\ManagedInstalls\Receipts\<identifier>.yaml` | An install receipt, when a managing client writes one |
| `HKLM\SOFTWARE\Cimian\Packages` value `ScriptPackage` | The marker for payload-free packages — shared, not per-package |
| Standard MSI registration | Under the usual `Uninstall` and Installer hives, hidden from Programs and Features for installer-type packages |

The receipt format is a small YAML document with `product` (name, version,
identifier, developer), `msi` (product code, upgrade code, MSI version, full
version) and `install` (date, method, install location) blocks. It exists
because the Windows Installer registry is inconsistent enough that a
tool-controlled record is worth keeping alongside it.

## Design decisions worth knowing

**Direct DTF, not WiX.** MSI tables are written with SQL through
`WixToolset.Dtf.WindowsInstaller`. No `candle`, no `light`, no `.wxs`. That is
what makes "no WiX Toolset required" true, and it is why the whole build is a
single self-contained executable.

**VBScript custom actions, not a managed CA DLL.** A Type 38 inline VBScript in
the `Target` column has no external dependency, works inside the msiexec
sandbox, and needs nothing installed on the endpoint. `Msxml2.DOMDocument.6.0`
and `ADODB.Stream` have been in the Windows base image since XP.

**Base64 in chunked string concatenations, not `-EncodedCommand`.** A single
inline command line hit three limits simultaneously — VBScript's ~1022-char
source line, `CreateProcess`'s 32,767-char command line, and `cmd.exe`'s 8,191 —
and silently no-opped the custom action for any non-trivial script. Building the
base64 from many 800-char chunks and passing only a short temp path sidesteps all
three.

**Synthetic file versions.** Stamping the package version onto unversioned
payload files is what makes the MSI authoritative for its payload. Without it,
Windows Installer's unversioned-file rule refuses to overwrite files it believes
were edited on disk.

**Pack-time script validation.** A script with a syntax error can never succeed
at install time; it fails on every device as an opaque 1603. Catching it at pack
time turns a fleet-wide outage into one failed build with a line number in the
CI log.
