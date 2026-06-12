# Research: sources/cmake/Modules/Platform/Windows-GNU.cmake

## Purpose
- Defines baseline platform behavior for `Windows-GNU`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__windows_compiler_gnu)`, `macro(__windows_compiler_gnu_abi)`.
- Important variables touched: `__WINDOWS_GNU`, `MINGW`, `_MSYSTEM_PREFIX`, `CMAKE_IMPORT_LIBRARY_PREFIX`, `CMAKE_SHARED_LIBRARY_PREFIX`, `CMAKE_SHARED_MODULE_PREFIX`, `CMAKE_STATIC_LIBRARY_PREFIX`, `CMAKE_EXECUTABLE_SUFFIX`.
- External tools or commands referenced: `ld`, `${CMAKE_${lang}_COMPILER}`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.
- Program probes: `CMAKE_GNUtoMS_VCVARS`.
- Runtime command dependencies inferred from the file: `ld`, `${CMAKE_${lang}_COMPILER}`.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `WINDOWS_GNU`, `MINGW`, `CMAKE_HOST_WIN32`, `CMAKE_SYSTEM_PREFIX_PATH`, `CMAKE_IMPORT_LIBRARY_PREFIX`, `CMAKE_SHARED_LIBRARY_PREFIX`, `CMAKE_SHARED_MODULE_PREFIX`, `CMAKE_STATIC_LIBRARY_PREFIX`, `CMAKE_EXECUTABLE_SUFFIX`, `CMAKE_IMPORT_LIBRARY_SUFFIX`, ....

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.
- Because the file runs external commands at configure time, host-environment differences can change behavior without any source change in the consuming project.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
