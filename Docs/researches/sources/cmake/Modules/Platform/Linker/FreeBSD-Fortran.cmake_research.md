# Research: sources/cmake/Modules/Platform/Linker/FreeBSD-Fortran.cmake

## Purpose
- Acts as a thin language-specific adapter that selects `Platform/Linker/FreeBSD-LLD-Fortran` as the linker configuration for this platform/compiler/language combination.

## Important APIs/Data Structures
- Key API surface is the top-level `include(...)` that pulls in the real platform/linker implementation; this wrapper itself does not define a new callable macro.

## Control Flow
- Execution is linear: CMake loads the file, hits a short comment/header, and immediately includes the more specific linker module named in the file. There is no local branching beyond whatever the included module performs.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/Platform/Linker/BSD-Linker-Initialize.cmake`, `sources/cmake/Modules/Platform/Linker/FreeBSD-GNU-Fortran.cmake`, `sources/cmake/Modules/Platform/Linker/FreeBSD-LLD-Fortran.cmake`.

## Integration Points
- Integration happens inside CMake’s platform-selection pipeline: the file is chosen by naming convention from platform, compiler, linker, and language IDs, and it ultimately influences `CMAKE_<LANG>_*` link rule variables consumed by generator backends.
- Notable state handoff variables: `CMAKE_SYSTEM_LINKER_TYPE`.

## Risks
- Risk is mostly drift by indirection: if the included linker module changes names or semantics, this wrapper silently inherits that behavior. Because the file has almost no local logic, mis-selection usually shows up only later as wrong link flags.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
