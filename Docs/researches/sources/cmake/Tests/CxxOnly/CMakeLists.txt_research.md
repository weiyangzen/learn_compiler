# Research: sources/cmake/Tests/CxxOnly/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `CxxOnly` by declaring targets such as testcxx1.my, testcxx2, testCxxModule, CxxOnly and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `set()`
- `if()`
- `endif()`
- `add_library()`
- `add_executable()`
- `target_link_libraries()`
- target `testcxx1.my` (static) from `libcxx1.cxx`
- target `testcxx2` (shared) from `libcxx2.cxx`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `set()`, `if()`, `endif()`, `add_library()`with control decisions around `if()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `testcxx1.my`
- link dependency `testcxx2`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 4 target(s), which is the main build-time assertion surface.
