# Research: sources/cmake/Modules/Platform/Linker/GNU.cmake

## Purpose
- Acts as a thin language-specific adapter that selects `a shared linker module` as the linker configuration for this platform/compiler/language combination.

## Important APIs/Data Structures
- Defined macros/functions: `function(__cmake_set_whole_archive_feature)`.
- Important variables touched: `__lang`, `CMAKE_${__lang}LINKER_PUSHPOP_STATE_SUPPORTED`, `CMAKE_${__lang}LINK_LIBRARY_USING_WHOLE_ARCHIVE`, `CMAKE_${__lang}LINK_LIBRARY_USING_WHOLE_ARCHIVE_SUPPORTED`, `CMAKE_${__lang}LINK_LIBRARY_WHOLE_ARCHIVE_ATTRIBUTES`.

## Control Flow
- Execution is linear: CMake loads the file, hits a short comment/header, and immediately includes the more specific linker module named in the file. There is no local branching beyond whatever the included module performs.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- Integration happens inside CMake’s platform-selection pipeline: the file is chosen by naming convention from platform, compiler, linker, and language IDs, and it ultimately influences `CMAKE_<LANG>_*` link rule variables consumed by generator backends.
- Notable state handoff variables: `CMAKE_LINKER`.

## Risks
- Risk is mostly drift by indirection: if the included linker module changes names or semantics, this wrapper silently inherits that behavior. Because the file has almost no local logic, mis-selection usually shows up only later as wrong link flags.
- Because the file runs external commands at configure time, host-environment differences can change behavior without any source change in the consuming project.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
