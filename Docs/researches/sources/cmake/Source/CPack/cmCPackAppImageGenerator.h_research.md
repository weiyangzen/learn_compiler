# Research: sources/cmake/Source/CPack/cmCPackAppImageGenerator.h

## Purpose
Declares the AppImage-specific CPack generator and its helper methods for AppDir validation and ELF patching.

## Important APIs/Data Structures
- Overrides `GetOutputExtension()`, `InitializeInternal()`, `SupportsComponentInstallation()`, and `PackageFiles()`.
- Private helpers locate desktop/icon/executable files, parse desktop entries, and patch RPATHs.
- Stores resolved paths to `appimagetool` and `patchelf`.

## Control Flow
The header shows a strict single-application flow: no component packaging, one packaging entry point, and helper methods centered on AppImage conventions.

## Dependencies
Inherits from `cmCPackGenerator`, uses `cm::optional`, and basic STL containers.

## Integration Points
Acts as the packaging adapter from generic CPack staging to AppImage’s required layout and external tools.

## Risks
The small API hides strong assumptions about Linux/ELF packaging and AppImage desktop-file conventions. Any helper contract change affects the whole packaging path.

## Test/Build Signals
Compilation coverage is modest; practical validation depends on AppImage generation tests in Linux-like environments.
