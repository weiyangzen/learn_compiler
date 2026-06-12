# Research: sources/cmake/Modules/Platform/SerenityOS-GNU.cmake

## Purpose
- Defines baseline platform behavior for `SerenityOS-GNU`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__serenity_compiler_gnu)`.
- Important variables touched: `CMAKE_EXE_LINKER_FLAGS_INIT`, `CMAKE_SHARED_LIBRARY_RUNTIME_${lang}_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_${lang}_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_${lang}_FLAG`, `CMAKE_SHARED_LIBRARY_SONAME_${lang}_FLAG`, `CMAKE_EXE_EXPORTS_${lang}_FLAG`, `CMAKE_SHARED_LIBRARY_CREATE_${lang}_FLAGS`, `CMAKE_${type}_LINK_STATIC_${lang}_FLAGS`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_EXE_LINKER_FLAGS_INIT`, `CMAKE_SHARED_LIBRARY_RUNTIME_`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_`, `CMAKE_SHARED_LIBRARY_SONAME_`, `CMAKE_EXE_EXPORTS_`, `CMAKE_SHARED_LIBRARY_CREATE_`.

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
