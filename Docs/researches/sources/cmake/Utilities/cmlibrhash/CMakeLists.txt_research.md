# Research: sources/cmake/Utilities/cmlibrhash/CMakeLists.txt

## Purpose
Defines how CMake builds the bundled `cmlibrhash` third-party library subset used by this repository.

## Important APIs/data structures
- `set(librhash_sources ...)` enumerates the source/header inventory compiled into the target.
- `add_library(cmlibrhash ${librhash_sources})` creates the library target.
- `target_compile_definitions(cmlibrhash PRIVATE NO_IMPORT_EXPORT)` disables import/export helpers in this build.
- Warning suppression logic mutates `CMAKE_C_FLAGS` depending on compiler family.

## Control flow
Configuration starts by declaring the project and then suppressing warnings for known compiler IDs to avoid noise from vendored code. It builds the source list, adds `${KWSYS_HEADER_ROOT}` to include directories, creates the `cmlibrhash` library target, injects `NO_IMPORT_EXPORT`, and installs the bundled `COPYING` file into the documentation destination.

## Dependencies
- Depends on CMake variables such as `CMAKE_C_COMPILER_ID`, `KWSYS_HEADER_ROOT`, and `CMake_INSTALL_DOC_DIR`.
- The source list references additional librhash files beyond this work item, including `rhash.c`, SHA families, `ustd.h`, and `util.c`.

## Integration points
- This target makes the librhash subset available to the larger CMake build as `cmlibrhash`.
- `NO_IMPORT_EXPORT` directly affects code paths in `algorithms.h`/`algorithms.c` related to import/export helpers.

## Risks
- Global warning suppression via `CMAKE_C_FLAGS` affects the full current directory scope, not just the target.
- The target source list must stay synchronized with the actual bundled subset; missing files or stale references would break configuration or link stages.

## Test/build signals
- Build signal: compiler-family branching shows this library is treated as third-party code whose warnings should not block the main build.
- Install signal: documentation packaging expects a `COPYING` file alongside the library sources.
