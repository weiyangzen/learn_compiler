# Research: sources/cmake/Modules/Platform/Linux.cmake

## Purpose
- Defines baseline platform behavior for `Linux`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Primary data surface is a set of `CMAKE_*`, platform, and toolchain variables that later CMake modules consume during compiler detection and rule generation.
- Important variables touched: `CMAKE_DL_LIBS`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_RPATH_ORIGIN_TOKEN`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_C_FLAG`, `CMAKE_SHARED_LIBRARY_SONAME_C_FLAG`, `CMAKE_EXE_EXPORTS_C_FLAG`, `CMAKE_PLATFORM_USES_PATH_WHEN_NO_SONAME`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/Platform/UnixPaths.cmake`.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_DL_LIBS`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_RPATH_ORIGIN_TOKEN`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_C_FLAG`, `CMAKE_SHARED_LIBRARY_SONAME_C_FLAG`, `CMAKE_EXE_EXPORTS_C_FLAG`, `CMAKE_PLATFORM_USES_PATH_WHEN_NO_SONAME`, `CMAKE_LINK_GROUP_USING_RESCAN`, `CMAKE_LINK_GROUP_USING_RESCAN_SUPPORTED`, ....

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
