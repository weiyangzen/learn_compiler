# Research: sources/cmake/Tests/FindDoxygen/AllTarget/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `AllTarget` and encodes the configuration logic exercised by this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `find_package()`
- `file()`
- `set()`
- `if()`
- `message()`
- `endif()`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `enable_testing()`, `find_package()`, `file()`, `set()`with control decisions around `find_package()`, `if()`.

## Dependencies
- package `Doxygen`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- External package discovery makes the scenario environment-sensitive and prone to false negatives when dependencies are absent or version-skewed.

## Test/Build Signals
- Depends on package-resolution success, which makes configuration logs an important debugging signal.
