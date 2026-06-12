# Research: sources/cmake/Modules/Platform/WindowsPaths.cmake

## Purpose
- Populates CMake’s default search prefixes, include paths, library paths, and install-prefix bookkeeping for this host family.

## Important APIs/Data Structures
- Primary data surface is a set of `CMAKE_*`, platform, and toolchain variables that later CMake modules consume during compiler detection and rule generation.
- Important variables touched: `__WINDOWS_PATHS_INCLUDED`, `_programfiles`.

## Control Flow
- Control flow is mainly ordered list construction: guard against duplicate inclusion, compute install-root related prefixes, append or prepend standard system search locations, and then toggle global library-path policies where needed.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_SYSTEM_NAME`, `WINDOWS_PATHS_INCLUDED`, `CMAKE_SYSTEM_PREFIX_PATH`, `CMAKE_PATH`, `CMAKE_INSTALL_DIR`, `CMAKE_ROOT`, `CMAKE_FIND_NO_INSTALL_PREFIX`, `CMAKE_INSTALL_PREFIX`, `CMAKE_STAGING_PREFIX`, `CMAKE_CROSSCOMPILING`, ....

## Risks
- Default path injection affects every subsequent `find_*` call. Over-broad prefixes can cause accidental host contamination during cross compilation, while missing prefixes can make packages appear absent.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
