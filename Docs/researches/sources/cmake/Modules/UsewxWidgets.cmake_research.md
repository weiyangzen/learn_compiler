# Research: sources/cmake/Modules/UsewxWidgets.cmake

## Purpose
Applies wxWidgets usage requirements discovered by `FindwxWidgets` to the current directory scope, serving as an older convenience layer before imported targets became the preferred model.

## Important APIs/Data Structures
- Consumes `wxWidgets_FOUND`, `wxWidgets_INCLUDE_DIRS`, `wxWidgets_LIBRARY_DIRS`, `wxWidgets_DEFINITIONS`, `wxWidgets_DEFINITIONS_DEBUG`, `wxWidgets_CXX_FLAGS`.
- Uses `include_directories`, `link_directories`, and directory properties `COMPILE_DEFINITIONS`/`COMPILE_DEFINITIONS_DEBUG`.

## Control Flow
- If `wxWidgets_FOUND` is true, it conditionally applies include dirs, library dirs, compile definitions, debug-only definitions, and appends a space-joined flags string to `CMAKE_CXX_FLAGS`.
- If not found, it emits a plain message indicating wxWidgets was requested but not found.

## Dependencies
- Assumes `find_package(wxWidgets)` already ran and populated the expected variables.

## Integration Points
- Older projects include this after `find_package(wxWidgets ...)` and then link `${wxWidgets_LIBRARIES}` manually.
- The module preserves the legacy directory-wide usage propagation pattern.

## Risks
- Like `Use_wxWindows`, it leaks compile and link state to all targets in scope.
- It does not link libraries itself, so consumers still need separate target/library linkage.
- A failed find is only reported as a message, which may delay actual failure until build/link time.

## Test/Build Signals
- Configure-time output is minimal; success is mostly visible through mutated directory properties and flags.
