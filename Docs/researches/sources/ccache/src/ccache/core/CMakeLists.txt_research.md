# Research: sources/ccache/src/ccache/core/CMakeLists.txt

## Purpose
This CMake file defines the `core` submodule’s source contribution to `ccache_framework`. It enumerates the core implementation translation units and appends all local headers for inclusion in the target and IDE metadata.

## Important APIs/data structures
- `set(sources ...)`: explicit list of core implementation files such as `atomicfile.cpp`, `cacheentry.cpp`, `manifest.cpp`, `result.cpp`, and statistics-related sources.
- `file(GLOB headers *.hpp)`: local header discovery.
- `target_sources(ccache_framework PRIVATE ${sources})`: attaches the full set to the parent target.

## Control flow
- At configure time, CMake constructs the source list from explicit `.cpp` entries.
- It globs local headers and appends them to the source list.
- It registers everything as private sources on `ccache_framework`.

## Dependencies
- Assumes `ccache_framework` already exists.
- Depends on the current directory containing the listed implementation files and headers.

## Integration points
- This file is the build-system bridge that makes the cache-entry, manifest, result, statistics, and atomic-file primitives available to the rest of ccache.
- Header inclusion in target sources aids IDE navigation and source packaging.

## Risks
- Manual `.cpp` enumeration means newly added core implementation files will be omitted until this list is updated.
- `file(GLOB headers *.hpp)` shares the usual reconfigure caveat for newly added headers.

## Test/build signals
- The strongest signal is link/build completeness of the `ccache_framework` target.
- Because the list includes many serialization and cache-management primitives, omissions here tend to surface as unresolved symbols or missing IDE visibility.
