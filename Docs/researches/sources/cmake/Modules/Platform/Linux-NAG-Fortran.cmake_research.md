# Research: sources/cmake/Modules/Platform/Linux-NAG-Fortran.cmake

## Purpose
- Defines baseline platform behavior for `Linux-NAG-Fortran`, mainly by setting canonical library/linker/path variables and including shared path logic.

## Important APIs/Data Structures
- Primary data surface is a set of `CMAKE_*`, platform, and toolchain variables that later CMake modules consume during compiler detection and rule generation.
- Important variables touched: `CMAKE_Fortran_VERBOSE_FLAG`, `CMAKE_SHARED_LIBRARY_CREATE_Fortran_FLAGS`, `CMAKE_SHARED_LIBRARY_RUNTIME_Fortran_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_Fortran_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_Fortran_FLAG`, `CMAKE_SHARED_LIBRARY_SONAME_Fortran_FLAG`, `CMAKE_SHARED_LIBRARY_LINK_Fortran_FLAGS`, `CMAKE_Fortran_LINKER_WRAPPER_FLAG`.

## Control Flow
- The module performs ordered variable initialization for platform defaults such as library suffixes, linker flags, and install/search policy. Conditional branches handle platform-specific distributions, generators, or cross-compiling quirks before shared path modules are included.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_Fortran_VERBOSE_FLAG`, `CMAKE_SHARED_LIBRARY_CREATE_Fortran_FLAGS`, `CMAKE_SHARED_LIBRARY_RUNTIME_Fortran_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_Fortran_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_Fortran_FLAG`, `CMAKE_SHARED_LIBRARY_SONAME_Fortran_FLAG`, `CMAKE_SHARED_LIBRARY_LINK_Fortran_FLAGS`, `CMAKE_Fortran_LINKER_WRAPPER_FLAG`, `CMAKE_Fortran_LINKER_WRAPPER_FLAG_SEP`, `CMAKE_Fortran_LINK_LIBRARY_USING_WHOLE_ARCHIVE_SUPPORTED`, ....

## Risks
- The module sets global platform defaults that are hard to override cleanly once downstream modules assume them. Distribution checks, suffix conventions, and link flag defaults can all become stale as toolchains evolve.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
