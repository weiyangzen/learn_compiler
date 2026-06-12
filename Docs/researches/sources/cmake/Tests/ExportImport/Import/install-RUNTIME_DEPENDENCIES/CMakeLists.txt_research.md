# Research: sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCIES/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `install-RUNTIME_DEPENDENCIES` by declaring targets such as sublib1, sublib2, lib, mod and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `set()`
- `include()`
- `add_executable()`
- `if()`
- `set_target_properties()`
- `endif()`
- `add_library()`
- `target_link_libraries()`
- target `sublib1` (shared) from `sublib1.c`
- target `sublib2` (shared) from `sublib2.c`

## Control Flow
Configuration proceeds through `set()`, `cmake_policy()`, `include()`, `add_executable()`, `if()`, `set_target_properties()`with control decisions around `if()`, `foreach()`, `install()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `dep6`
- link dependency `dep7`
- link dependency `dep1`
- link dependency `dep2`
- link dependency `dep3`
- link dependency `dep4`
- link dependency `dep5`
- link dependency `dep10`
- link dependency `dep8`
- link dependency `dep9`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCIES/main.c`
- Touches sibling `sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCIES/sublib1.c`
- Touches sibling `sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCIES/sublib2.c`

## Risks
- Install/export checks are sensitive to platform-specific artifact naming, path layout, and generator-expression evaluation.
- The file participates in platform-specific behavior, so portability expectations must be read narrowly.

## Test/Build Signals
- Declares 6 target(s), which is the main build-time assertion surface.
- Exercises install/export behavior, indicating verification happens after generation or installation as well as compilation.
