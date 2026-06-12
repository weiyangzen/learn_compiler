# Research: sources/cmake/Modules/Platform/SunOS-PathScale.cmake

## Purpose
- Defines baseline platform behavior for `SunOS-PathScale`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__sunos_compiler_pathscale)`.
- Important variables touched: `__SUNOS_COMPILER_PATHSCALE`, `CMAKE_${lang}_COMPILE_OPTIONS_PIC`, `CMAKE_${lang}_COMPILE_OPTIONS_PIE`, `CMAKE_SHARED_LIBRARY_${lang}_FLAGS`, `CMAKE_SHARED_LIBRARY_CREATE_${lang}_FLAGS`, `CMAKE_SHARED_LIBRARY_RUNTIME_${lang}_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_${lang}_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_SONAME_${lang}_FLAG`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_SHARED_LIBRARY_`, `CMAKE_SHARED_LIBRARY_CREATE_`, `CMAKE_SHARED_LIBRARY_RUNTIME_`, `CMAKE_SHARED_LIBRARY_SONAME_`.

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
