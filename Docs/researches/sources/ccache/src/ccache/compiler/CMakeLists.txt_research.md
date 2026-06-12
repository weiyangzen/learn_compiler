# Research: sources/ccache/src/ccache/compiler/CMakeLists.txt

## Purpose
This CMake fragment defines the compiler-helper submodule’s contribution to the `ccache_framework` target. It enumerates concrete source files and automatically appends all local headers so the compiler-related translation units are built and visible in IDE/project generators.

## Important APIs/data structures
- `set(sources clang.cpp msvc.cpp)`: explicit translation-unit list.
- `file(GLOB headers *.hpp)`: header discovery for the subdirectory.
- `target_sources(ccache_framework PRIVATE ${sources})`: attaches both sources and headers to the parent target.

## Control flow
- During configure time, CMake seeds the `sources` list with the two implementation files.
- It then globs all `*.hpp` files in the directory and appends them.
- Finally, it registers the combined list as private sources of `ccache_framework`.

## Dependencies
- Assumes a parent CMake context already created the `ccache_framework` target.
- Depends on the local directory containing the expected `clang.cpp`, `msvc.cpp`, and corresponding headers.

## Integration points
- Integrates the compiler-family helper code into the main ccache library/framework build.
- By listing headers as target sources, it improves IDE visibility and sometimes packaging/source-group behavior without changing link output.

## Risks
- `file(GLOB headers *.hpp)` is convenient but can hide new-file pickup issues on some CMake workflows unless reconfiguration occurs.
- The target name is hard-coded; if the parent build renames or removes `ccache_framework`, this fragment fails.

## Test/build signals
- This file is purely build metadata. Its main signal is whether the compiler helper sources are compiled as part of the target.
- Adding a new compiler helper source requires updating `set(sources ...)` unless the project intentionally keeps only headers under the glob.
