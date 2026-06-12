# Research: sources/cmake/Source/CPack/cmCPackAppImageGenerator.cxx

## Purpose
Implements AppImage packaging by validating AppDir conventions, creating required symlinks/AppRun, rewriting ELF RPATHs, and invoking `appimagetool`.

## Important APIs/Data Structures
- `InitializeInternal()` locates `appimagetool` and `patchelf`.
- `PackageFiles()` performs the full AppImage workflow.
- `FindFile()` and `FindDesktopFile()` resolve installed content by basename or configured desktop file.
- `ParseDesktopFile()` extracts keys from `[Desktop Entry]`.
- `ChangeRPath()` and `PatchElfSetRPath()` rewrite executable/shared-library search paths to `$ORIGIN/../lib`.

## Control Flow
Packaging requires a desktop file, then validates icon and executable references against installed files. It creates top-level symlinks for the desktop file and icon, reuses or synthesizes `AppRun`, ensures it is executable, patches ELF RPATHs for bundled binaries/libraries, builds the `appimagetool` command from many optional `CPACK_APPIMAGE_*` flags, and finally shells out.

## Dependencies
Uses generic CPack file lists, ELF inspection via `cmELF`, external tools via `cmSystemTools`, desktop-file parsing helpers from `cmsys`, and filesystem permission APIs.

## Integration Points
Consumes `CPACK_APPIMAGE_*` options plus `CPACK_PACKAGE_ICON` and package filename settings. Works entirely against the staged AppDir rooted at `toplevel`.

## Risks
This generator is highly convention-driven: desktop-file `Icon` and `Exec` must match actual installed artifacts, and RPATH rewriting assumes ELF binaries that are compatible with `patchelf`. Symlink creation and external-tool availability make it environment-sensitive.

## Test/Build Signals
End-to-end packaging tests are the main signal: valid desktop/icon/executable combinations, preexisting `AppRun`, RPATH changes on ELF files, and `appimagetool` command construction. Compile-time signals are limited.
