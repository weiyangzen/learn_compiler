# Research: sources/ccache/cmake/FindFmt.cmake

## Purpose
This custom finder resolves the fmt formatting library, preferring a suitable system library and otherwise indicating that the bundled copy should be used.

## Important APIs/Data Structures
- Search variables: `FMT_INCLUDE_DIR`, `FMT_LIBRARY`.
- Imported target: `dep_fmt` when a system install is accepted.
- Version parsing from `FMT_VERSION` in either `fmt/base.h` or `fmt/core.h`.

## Control Flow
It exits if already found, respects bundled mode when `DEPS=DOWNLOAD` or `DEP_FMT=BUNDLED`, otherwise searches headers and library, parses the packed integer version macro into `major.minor.patch`, and creates an imported target when the version is sufficient. If not found, it prints a bundled fallback notice.

## Dependencies
It depends on the system layout of fmt headers and libraries and on `register_dependency` from `Utils.cmake`.

## Integration Points
- Activated via `Dependencies.cmake`.
- `src/ccache/CMakeLists.txt` links `dep_fmt` publicly into `ccache_framework`.

## Risks
As with several bundled-preferring modules, failure to create `dep_fmt` here is only safe if another part of the build later defines the bundled target. The version parser assumes fmt keeps exposing the integer `FMT_VERSION` macro.

## Test/Build Signals
Configuration messages reporting either a system fmt library or bundled fallback are the main signals, followed by successful linking of `ccache_framework`.
