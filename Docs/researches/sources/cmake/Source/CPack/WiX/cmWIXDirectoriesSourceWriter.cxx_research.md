# Research: sources/cmake/Source/CPack/WiX/cmWIXDirectoriesSourceWriter.cxx

## Purpose
Implements the WiX directory-fragment writer responsible for install-root hierarchy and special shell folders.

## Important APIs/Data Structures
- `EmitStartMenuFolder()`, `EmitDesktopFolder()`, and `EmitStartupFolder()` emit well-known directory nodes.
- `EmitRemoveFolderComponentOnUserInstall()` creates a cleanup component for per-user installs using `RemoveFolder` plus an HKCU registry key path.
- `BeginInstallationPrefixDirectory()` and `EndInstallationPrefixDirectory()` expand the install root path into nested `Directory` nodes and optionally wrap it in a standard root folder.
- `InstallationPrefixDirectory` records whether a standard directory wrapper was used and how many nested directories were opened.

## Control Flow
Construction interprets `cmWIXInstallScope` into a `PerUserInstall` flag. During source generation the writer first opens any required standard root directory, then emits nested path components until `INSTALL_ROOT`, and later closes them in reverse. Per-user installs optionally get extra cleanup components to remove directories on uninstall.

## Dependencies
Built on `cmWIXSourceWriter`, uses install-scope enum values and path splitting from `cmSystemTools`.

## Integration Points
Called exclusively from `cmCPackWIXGenerator::CreateWiXSourceFiles()` while building `directories.wxs`, and its cleanup component ids are fed back into feature definitions.

## Risks
Install-root expansion is path-string driven, so unusual `CPACK_PACKAGE_INSTALL_DIRECTORY` values can affect directory depth and ids. Per-user cleanup relies on registry-backed key paths; wrong scope selection changes uninstall behavior materially.

## Test/Build Signals
Best validated by inspecting generated `directories.wxs` for per-user/per-machine cases and nested install prefixes, then confirming uninstall cleanup behavior in MSI tests.
