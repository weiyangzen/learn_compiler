# Research: sources/cmake/Modules/Platform/NetBSD-GNU.cmake

## Purpose
- Defines baseline platform behavior for `NetBSD-GNU`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__netbsd_compiler_gnu)`.
- Important variables touched: `CMAKE_${lang}_USING_LINKER_SYSTEM`, `CMAKE_${lang}_USING_LINKER_LLD`, `CMAKE_${lang}_USING_LINKER_BFD`, `CMAKE_${lang}_USING_LINKER_GOLD`, `CMAKE_${lang}_USING_LINKER_MOLD`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
