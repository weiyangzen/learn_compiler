# Research: sources/cmake/Tests/ExternalProjectSourceSubdir/Example/subdir/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `subdir` and encodes the configuration logic exercised by this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- The artifact is intentionally tiny, which is good for isolation but means failures often reflect surrounding CMake wiring rather than the file itself.

## Test/Build Signals
- Build feedback is mostly structural: the file exists so the surrounding test can assert that generation, discovery, or dependency scanning behaves as expected.
