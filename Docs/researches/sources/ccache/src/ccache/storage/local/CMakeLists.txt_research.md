# Research: sources/ccache/src/ccache/storage/local/CMakeLists.txt
## Purpose
Adds the local storage backend sources and headers to the shared `ccache_framework` target.

## Important APIs/Data Structures
- Source list includes `localstorage.cpp`, `statsfile.cpp`, and `util.cpp`.
- Uses `file(GLOB headers *.hpp)` and `target_sources(ccache_framework PRIVATE ${sources})`.

## Control Flow
- Collects backend-local implementation files and headers, then appends them to the existing framework target.

## Dependencies
- Depends on the parent build having already defined `ccache_framework`.

## Integration Points
- This build script is the inclusion point for the local storage backend that many files in the researched set depend on conceptually (`LocalStorage`, stats files, raw result paths).

## Risks
- Like the parent storage CMake file, `file(GLOB ...)` can hide newly added headers from some incremental build flows until CMake regenerates.

## Test/Build Signals
- Build-system-only file; verification is primarily “does the target include the expected backend sources and headers.”
