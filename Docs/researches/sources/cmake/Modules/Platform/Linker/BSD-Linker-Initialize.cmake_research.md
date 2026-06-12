# Research: sources/cmake/Modules/Platform/Linker/BSD-Linker-Initialize.cmake

## Purpose
- Probes the system linker and caches the linker-family choice used by downstream platform linker modules.

## Important APIs/Data Structures
- Important variables touched: `_CMAKE_SYSTEM_LINKER_TYPE`.
- External tools or commands referenced: `${CMAKE_LINKER}`.

## Control Flow
- On first load the module runs `CMAKE_LINKER --version`, interprets the output, and caches `_CMAKE_SYSTEM_LINKER_TYPE` as `GNU` or `LLD`. Later loads short-circuit because the cache entry already exists.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.
- Runtime command dependencies inferred from the file: `${CMAKE_LINKER}`.

## Integration Points
- Integration happens inside CMake’s platform-selection pipeline: the file is chosen by naming convention from platform, compiler, linker, and language IDs, and it ultimately influences `CMAKE_<LANG>_*` link rule variables consumed by generator backends.
- Notable state handoff variables: `CMAKE_SYSTEM_LINKER_TYPE`, `CMAKE_LINKER`.

## Risks
- The linker probe assumes that `--version` output containing `LLD` is sufficient to classify the system linker; unusual wrappers or vendor-branded output could misclassify the linker and route later modules down the wrong family path.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
