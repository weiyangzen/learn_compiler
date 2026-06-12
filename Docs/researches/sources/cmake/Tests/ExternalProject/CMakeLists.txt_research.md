# Research: sources/cmake/Tests/ExternalProject/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `ExternalProject` and encodes the configuration logic exercised by this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `if()`
- `endif()`
- `include()`
- `find_package()`
- `set()`
- `message()`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `if()`, `cmake_policy()`, `endif()`, `include()`with control decisions around `if()`, `find_package()`, `add_custom_target()`.

## Dependencies
- package `CVS`
- package `Subversion`
- package `Git`
- package `Hg`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExternalProject/gitrepo.bash`
- Touches sibling `sources/cmake/Tests/ExternalProject/gitrepo.bash`

## Risks
- External package discovery makes the scenario environment-sensitive and prone to false negatives when dependencies are absent or version-skewed.

## Test/Build Signals
- Depends on package-resolution success, which makes configuration logs an important debugging signal.
