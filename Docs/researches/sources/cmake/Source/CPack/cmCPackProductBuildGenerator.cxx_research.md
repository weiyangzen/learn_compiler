# Research: sources/cmake/Source/CPack/cmCPackProductBuildGenerator.cxx

## Purpose
Implements the modern macOS `productbuild`/`pkgbuild` generator on top of `cmCPackPKGGenerator`. It creates component packages, assembles distribution resources, and invokes Apple's packaging tools to produce the final `.pkg`.

## Important APIs/Data Structures
- `PackageFiles()` is the main orchestration routine.
- `InitializeInternal()` locates `pkgbuild` and `productbuild` and sets the default install prefix.
- `RunProductBuild()` is the common process-launch wrapper for Apple packaging commands.
- `GenerateComponentPackage()` builds an individual component or monolithic package using `pkgbuild`.
- `GetComponentScript()` resolves option names like `CPACK_PREFLIGHT_<COMP>_SCRIPT`.

## Control Flow
`PackageFiles()` creates `Contents/Packages`, builds either one package per component or a single package from the staged tree, optionally copies a user-provided resources directory, ensures license/readme/welcome resources exist, calls `WriteDistributionFile()` from the PKG base class, assembles the final `productbuild` command with optional identifier/signing/keychain arguments, and runs it.

`GenerateComponentPackage()` builds each leaf package: it computes the package path, resolves pre/postflight scripts, creates a per-component `scripts` directory, copies scripts into installer names like `preinstall`/`postinstall`, derives the package identifier, assembles the `pkgbuild` command, optionally adds a component plist, and runs it.

## Dependencies
- Inherits XML/resource helpers from `cmCPackPKGGenerator`.
- Uses `cmSystemTools` and `cmGeneratedFileStream` for directories, command execution, and log capture.
- Depends on external Apple tools `pkgbuild` and `productbuild`.
- Uses CPack options for signing, identifiers, versioning, script selection, and resource directories.

## Integration Points
- Consumes component metadata from the base generator and distribution XML from `cmCPackPKGGenerator`.
- Integrates with macOS signing through `CPACK_PRODUCTBUILD_IDENTITY_NAME`, `CPACK_PRODUCTBUILD_KEYCHAIN_PATH`, `CPACK_PKGBUILD_IDENTITY_NAME`, and related options.
- Emits log files like `ProductBuildOutput.log` when external command execution fails.

## Risks
- External-tool dependency is absolute; packaging fails if Apple command-line tools are missing or their CLI behavior changes.
- Script handling assumes copied scripts are valid installer hooks and sets permissive permissions without extra validation.
- Component identifiers and signing options are string-composed, so malformed user input directly affects produced packages.
- Partial failures can leave staged package trees behind, making post-mortem debugging necessary.

## Test/Build Signals
The strongest signals are successful discovery of `pkgbuild`/`productbuild`, valid generation of component packages under `Contents/Packages`, and a final installable `.pkg`. Tests should cover signed vs unsigned builds, component vs monolithic packaging, pre/postflight scripts, and resource directory injection.
