# Research: sources/ccache/src/ccache/storage/CMakeLists.txt
## Purpose
Defines the storage-layer build aggregation for the `ccache_framework` target and delegates to local and remote storage subdirectories.

## Important APIs/Data Structures
- `add_subdirectory(local)`
- `add_subdirectory(remote)`
- Source list with `storage.cpp` plus all `*.hpp` headers via `file(GLOB headers *.hpp)`
- `target_sources(ccache_framework PRIVATE ${sources})`

## Control Flow
- CMake first brings in the local and remote storage submodules, then adds common storage sources and headers to the framework target.

## Dependencies
- Depends on CMake and the existence of `ccache_framework`, `local`, and `remote` subdirectories.

## Integration Points
- This file is the build-time junction where storage abstractions and backend-specific implementations are assembled into the main library/framework target.

## Risks
- Header inclusion uses `file(GLOB ...)`, so CMake may require regeneration for newly added headers depending on generator behavior.

## Test/Build Signals
- The explicit subdirectory split signals a modular storage architecture; build failures here would block both local and remote backend integration.
