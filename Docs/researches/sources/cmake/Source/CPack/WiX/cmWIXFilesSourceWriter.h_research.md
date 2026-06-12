# Research: sources/cmake/Source/CPack/WiX/cmWIXFilesSourceWriter.h

## Purpose
Declares the specialized writer for `files.wxs`.

## Important APIs/Data Structures
- Exposes methods for shortcut/uninstall entries, registry markers, empty-directory components, and file components.
- Carries install-scope-derived `PerUserInstall` state plus `ComponentKeysRegistryPath`.

## Control Flow
The interface is component-oriented: callers ask the writer to emit one logical MSI component at a time and receive component ids back where needed.

## Dependencies
Builds on `cmWIXSourceWriter`, `cmWIXPatch`, `cmWIXShortcut`, install-scope enum, and `cmInstalledFile`.

## Integration Points
Central output surface for the WiX generator’s recursive filesystem traversal and shortcut emission.

## Risks
The returned component ids are part of higher-level feature wiring; any convention change here would cascade into generator and patch logic.

## Test/Build Signals
Structural compile-time signal; runtime correctness needs XML and MSI behavior testing.
