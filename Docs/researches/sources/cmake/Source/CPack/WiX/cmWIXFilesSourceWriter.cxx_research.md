# Research: sources/cmake/Source/CPack/WiX/cmWIXFilesSourceWriter.cxx

## Purpose
Implements WiX file-fragment emission for installed files, empty directories, registry key paths, shortcuts, uninstall shortcuts, and ACLs.

## Important APIs/Data Structures
- `EmitShortcut()`, `EmitRemoveFolder()`, `EmitInstallRegistryValue()`, and `EmitUninstallShortcut()` build common XML fragments.
- `EmitComponentCreateFolder()` creates components for empty directories or ACL-bearing directories.
- `EmitComponentFile()` creates the core `<Component><File/></Component>` structure, chooses GUID strategy, applies file/component patch fragments, sets per-user registry key paths, and emits ACLs.
- Internal `PerUserInstall` and `ComponentKeysRegistryPath` control MSI key-path behavior.

## Control Flow
Construction derives install scope. For each file or empty directory discovered by the generator, the writer opens a `DirectoryRef`, emits the corresponding component, optionally emits registry key-path data for per-user installs, writes file metadata including source path and read-only state, applies patches and ACLs, then closes the component.

## Dependencies
Depends on `cmInstalledFile` properties, `cmCMakeToWixPath`, ACL helper, platform permission APIs, and the patch subsystem.

## Integration Points
Called from recursive directory traversal in the main WiX generator. Returned component ids are immediately referenced by `cmWIXFeaturesSourceWriter`, and shortcut helpers are used later when building dedicated shortcut components.

## Risks
Per-user installs cannot rely on WiX auto-generated GUID/key-path behavior, so this file hardcodes alternate registry-based handling. Long-path handling differs for WiX 4 on Windows. File properties such as `CPACK_NEVER_OVERWRITE`, `CPACK_PERMANENT`, and ACL metadata materially alter MSI semantics.

## Test/Build Signals
High-value integration tests include per-user installs, long source paths, read-only file handling, ACL emission, and patch-fragment application to both component and file ids.
