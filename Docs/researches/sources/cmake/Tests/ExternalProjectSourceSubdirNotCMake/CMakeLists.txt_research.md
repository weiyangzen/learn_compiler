# Research: sources/cmake/Tests/ExternalProjectSourceSubdirNotCMake/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `ExternalProjectSourceSubdirNotCMake` and encodes the configuration logic exercised by this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `include()`
- `if()`
- `message()`
- `endif()`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `include()`, `find_program()`, `if()`, `message()`with control decisions around `if()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Build feedback is mostly structural: the file exists so the surrounding test can assert that generation, discovery, or dependency scanning behaves as expected.
