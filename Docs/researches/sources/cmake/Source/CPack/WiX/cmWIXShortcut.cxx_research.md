# Research: sources/cmake/Source/CPack/WiX/cmWIXShortcut.cxx

## Purpose
Implements collection and emission of WiX shortcut definitions derived from installed-file properties and package executable settings.

## Important APIs/Data Structures
- `cmWIXShortcuts::insert()` stores shortcuts grouped by type and target file id.
- `EmitShortcuts()` emits all shortcuts of one type and appends the corresponding install-registry marker.
- `AddShortcutTypes()` summarizes which shortcut folders are needed.
- `CreateFromProperties()` and `CreateFromProperty()` derive shortcut records from `CPACK_START_MENU_SHORTCUTS`, `CPACK_DESKTOP_SHORTCUTS`, and `CPACK_STARTUP_SHORTCUTS`.

## Control Flow
Shortcut metadata is accumulated first, then emitted later when the generator knows which directory references and feature components to create. Emission chooses id prefixes by shortcut type and writes registry markers so MSI can track shortcut installation.

## Dependencies
Uses `cmInstalledFile` for property lookup and delegates concrete XML emission to `cmWIXFilesSourceWriter`.

## Integration Points
Collected during file traversal in `cmCPackWIXGenerator::AddDirectoryAndFileDefinitions()`, then consumed by `CreateShortcuts()` to create dedicated shortcut components.

## Risks
The map structure preserves multiple shortcuts per file id, but deduplication is not attempted. Registry-key side effects are bundled into emission, so missing emission for a type also loses the install marker.

## Test/Build Signals
Best tested through WiX source generation for installed files with shortcut properties and through package-executable shortcut scenarios.
