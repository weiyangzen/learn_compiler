# Research: sources/cmake/Tests/ExternalProjectLocal/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `ExternalProjectLocal` and encodes the configuration logic exercised by this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `if()`
- `endif()`
- `include()`
- `option()`
- `set_property()`
- `else()`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `if()`, `cmake_policy()`, `endif()`, `include()`with control decisions around `if()`, `foreach()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExternalProjectLocal/Step1Patch.cmake`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Build feedback is mostly structural: the file exists so the surrounding test can assert that generation, discovery, or dependency scanning behaves as expected.
