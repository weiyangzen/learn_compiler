# Research: sources/cmake/Modules/Platform/Windows-OpenWatcom.cmake

## Purpose
- Defines baseline platform behavior for `Windows-OpenWatcom`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__windows_open_watcom)`.
- Important variables touched: `CMAKE_BUILD_TYPE_INIT`, `CMAKE_C_COMPILE_OPTIONS_DLL`, `CMAKE_SHARED_LIBRARY_C_FLAGS`, `CMAKE_RC_COMPILER`, `CMAKE_WATCOM_RUNTIME_LIBRARY_DEFAULT`, `_br_bm`, `CMAKE_${lang}_STANDARD_INCLUDE_DIRECTORIES`, `CMAKE_${lang}_CREATE_WIN32_EXE`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_BUILD_TYPE_INIT`, `CMAKE_SHARED_LINKER_FLAGS_INIT`, `CMAKE_MODULE_LINKER_FLAGS_INIT`, `CMAKE_C_COMPILE_OPTIONS_DLL`, `CMAKE_SHARED_LIBRARY_C_FLAGS`, `CMAKE_RC_COMPILER`, `WINDOWS_WATCOM_CMP0136`, `CMAKE_WATCOM_RUNTIME_LIBRARY_DEFAULT`, `CMAKE_C_FLAGS_INIT`, `WIN32`, ....

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
