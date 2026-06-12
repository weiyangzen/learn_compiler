# Research: sources/ccache/src/ccache/CMakeLists.txt

## Purpose
This CMake file defines the core `ccache_framework` static library, wires its source list and dependencies, and adds immediate subdirectories for compiler, core, storage, and utility layers.

## Important APIs/Data Structures
- Source list variable: `source_files`, seeded with major `.cpp` units and later extended with conditional files and globbed headers.
- Main target: `ccache_framework`.
- Conditional compile definitions and links for `REDIS_STORAGE_BACKEND` and `HTTP_STORAGE_BACKEND`.
- Secondary target: `test-lockfile`.

## Control Flow
The file builds the source list, conditionally appends `inodecache.cpp` and `signalhandler.cpp`, globs headers, creates `ccache_framework`, appends Windows extra libs if needed, links public and private dependency targets, sets include directories, enables optional backend-specific definitions and libraries, creates `test-lockfile`, and adds four subdirectories.

## Dependencies
It depends on prior CMake modules having defined imported dependency targets such as `dep_blake3`, `dep_fmt`, `dep_tlexpected`, `dep_xxhash`, `dep_zstd`, `standard_settings`, and `standard_warnings`.

## Integration Points
- This is the build nexus for the files `argprocessing.cpp`, `argprocessing.hpp`, and `argsinfo.hpp`.
- Downstream executables and tests link through `ccache_framework`.

## Risks
Using `file(GLOB headers *.hpp)` trades explicitness for convenience and can hide dependency changes from CMake unless regeneration occurs appropriately. Backend link behavior is also option-sensitive and assumes the dependency targets exist when enabled.

## Test/Build Signals
Successful generation and linkage of `ccache_framework` and `test-lockfile` are the direct build signals.
