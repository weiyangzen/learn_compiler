# Research: sources/cmake/Modules/Use_wxWindows.cmake

## Purpose
Legacy deprecated wrapper that finds wxWidgets under its older `wxWindows` naming and applies the discovered usage requirements to the current directory scope.

## Important APIs/Data Structures
- Emits a `DEPRECATION` message immediately.
- Calls `find_package(wxWindows)`.
- Consumes `WXWINDOWS_INCLUDE_DIR`, `WXWINDOWS_LINK_DIRECTORIES`, `WXWINDOWS_LIBRARIES`, `CMAKE_WXWINDOWS_CXX_FLAGS`, `WXWINDOWS_DEFINITIONS`.

## Control Flow
- Warns that the module is deprecated.
- Runs `find_package(wxWindows)`.
- If found, applies include dirs, link dirs, link libraries, appends compiler flags to `CMAKE_CXX_FLAGS`, and adds definitions.
- If not found, emits `SEND_ERROR`.

## Dependencies
- Depends on the legacy `FindwxWindows`/compatibility lookup behavior exposed through `find_package(wxWindows)`.

## Integration Points
- Intended for older projects that want wx usage requirements applied directory-wide rather than per target.

## Risks
- Uses global directory and flag mutation.
- Appending to `CMAKE_CXX_FLAGS` is hard to reason about and affects all later targets.
- Missing package only causes a configure `SEND_ERROR`, not a target-scoped failure.

## Test/Build Signals
- Deprecation warning and missing-package error are the configure-time signals.
- Successful setup is reflected in populated include/link settings in the current directory.
