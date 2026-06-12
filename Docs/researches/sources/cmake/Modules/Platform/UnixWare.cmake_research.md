# Research: sources/cmake/Modules/Platform/UnixWare.cmake

## Purpose
- Defines baseline platform behavior for `UnixWare`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Primary data surface is a set of `CMAKE_*`, platform, and toolchain variables that later CMake modules consume during compiler detection and rule generation.
- Important variables touched: `CMAKE_C_COMPILE_OPTIONS_PIC`, `CMAKE_C_COMPILE_OPTIONS_PIE`, `_CMAKE_C_PIE_MAY_BE_SUPPORTED_BY_LINKER`, `CMAKE_C_LINK_OPTIONS_PIE`, `CMAKE_C_LINK_OPTIONS_NO_PIE`, `CMAKE_SHARED_LIBRARY_C_FLAGS`, `CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/Platform/UnixPaths.cmake`.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_C_COMPILE_OPTIONS_PIC`, `CMAKE_C_COMPILE_OPTIONS_PIE`, `CMAKE_C_PIE_MAY_BE_SUPPORTED_BY_LINKER`, `CMAKE_C_LINK_OPTIONS_PIE`, `CMAKE_C_LINK_OPTIONS_NO_PIE`, `CMAKE_SHARED_LIBRARY_C_FLAGS`, `CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS`.

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
