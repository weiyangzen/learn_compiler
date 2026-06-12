# Research: sources/cmake/Source/CPack/WiX/cmWIXDirectoriesSourceWriter.h

## Purpose
Declares the specialized WiX writer for `directories.wxs`.

## Important APIs/Data Structures
- Adds directory-specific emission methods on top of `cmWIXSourceWriter`.
- `InstallationPrefixDirectory` tracks begin/end state for nested installation directories.
- Stores `PerUserInstall` and `ComponentKeysRegistryPath`, which drive uninstall-cleanup component generation.

## Control Flow
The API reflects two responsibilities: emit shell folders and manage a scoped installation-prefix directory stack.

## Dependencies
Inherits from `cmWIXSourceWriter` and uses `cmWIXInstallScope`.

## Integration Points
Used by the WiX generator during directory fragment creation and uninstall-cleanup component registration.

## Risks
The begin/end pairing API depends on callers preserving the returned depth metadata correctly; mismatches would corrupt generated XML structure.

## Test/Build Signals
Structural compile-time signal only. Runtime confidence requires generated-directory-fragment tests.
