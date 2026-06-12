# Research: sources/cmake/Modules/Platform/Windows-Embarcadero.cmake

## Purpose
- Defines baseline platform behavior for `Windows-Embarcadero`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__embarcadero_language)`.
- Important variables touched: `__WINDOWS_EMBARCADERO`, `BORLAND`, `__pch_header_C`, `__pch_header_CXX`, `__pch_header_OBJC`, `__pch_header_OBJCXX`, `_tW`, `_tC`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `WINDOWS_EMBARCADERO`, `CMAKE_LIBRARY_PATH_FLAG`, `CMAKE_LINK_LIBRARY_FLAG`, `CMAKE_FIND_LIBRARY_SUFFIXES`, `CMAKE_START_TEMP_FILE`, `CMAKE_END_TEMP_FILE`, `CMAKE_VERBOSE_MAKEFILE`, `CMAKE_MANGLE_OBJECT_FILE_NAMES`, `CMAKE_BUILD_TYPE`, `CMAKE_JOB_POOL_LINK`, ....

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
