# Research: sources/cmake/Modules/Platform/Windows-OrangeC.cmake

## Purpose
- Defines baseline platform behavior for `Windows-OrangeC`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__windows_compiler_orangec)`.
- Important variables touched: `CMAKE_LINK_LIBRARY_SUFFIX`, `CMAKE_STATIC_LIBRARY_SUFFIX`, `CMAKE_IMPORT_LIBRARY_SUFFIX`, `CMAKE_FIND_LIBRARY_PREFIXES`, `CMAKE_FIND_LIBRARY_SUFFIXES`, `CMAKE_${lang}_CREATE_WIN32_EXE`, `CMAKE_${lang}_CREATE_CONSOLE_EXE`, `CMAKE_RC_COMPILER_INIT`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_LINK_LIBRARY_SUFFIX`, `CMAKE_STATIC_LIBRARY_SUFFIX`, `CMAKE_IMPORT_LIBRARY_SUFFIX`, `CMAKE_FIND_LIBRARY_PREFIXES`, `CMAKE_FIND_LIBRARY_SUFFIXES`, `WIN32_EXE`, `CMAKE_C_COMPILER_VERSION`, `CMAKE_RC_COMPILER_INIT`.

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
