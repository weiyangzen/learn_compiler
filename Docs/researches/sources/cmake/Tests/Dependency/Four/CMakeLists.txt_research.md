# Research: sources/cmake/Tests/Dependency/Four/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Four` by declaring targets such as Four and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `add_library()`
- `target_link_libraries()`
- target `Four` from `FourSrc.c`

## Control Flow
Configuration proceeds through `include_directories()`, `add_library()`, `target_link_libraries()`, `add_dependencies()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `One`
- link dependency `Two`
- link dependency `NoDepA`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Four/FourSrc.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 1 target(s), which is the main build-time assertion surface.
