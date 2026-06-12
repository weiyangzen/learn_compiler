# Research: sources/cmake/Modules/CMakeImportBuildSettings.cmake

## Purpose
This deprecated stub remains only so older code can still call `CMAKE_IMPORT_BUILD_SETTINGS` without the module disappearing entirely. It no longer imports any real settings and exists only to preserve the historical interface surface.

## Important APIs/data structures
Its sole API is the macro `CMAKE_IMPORT_BUILD_SETTINGS(SETTINGS_FILE)`. The only significant behavior is emitting `SEND_ERROR` when the argument is empty.

## Control flow
The macro checks whether the caller passed a non-empty filename. If not, it emits `SEND_ERROR`; otherwise it does nothing.

## Dependencies
There are no real runtime dependencies because the module intentionally performs no import work. Its only dependency is the calling code still expecting the symbol to exist.

## Integration points
Historically this paired with `CMakeExportBuildSettings.cmake`, but in current CMake both are effectively compatibility placeholders. Existing generated or external files can still reference the macro without crashing, but they will not receive imported compiler state.

## Risks
Silent no-op behavior is the main hazard because callers may assume imported settings were applied when nothing happened. That can lead to subtle downstream misconfiguration instead of an immediate, obvious failure.

## Test/build signals
The only direct signal is `SEND_ERROR` when no argument is provided. Otherwise success is just the absence of action, with any real problems deferred to later build steps that expected imported settings.
