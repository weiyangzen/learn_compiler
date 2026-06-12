# Research: sources/cmake/Tests/ExternalProjectSubdir/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `ExternalProjectSubdir` by declaring targets such as PreSubdir1Interface and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `include()`
- `file()`
- `add_custom_target()`
- `add_library()`
- target `PreSubdir1Interface` (interface)

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `include()`, `file()`, `add_custom_target()`, `add_library()`with control decisions around `add_custom_target()`and culminates in target declarations that encode the expected compile/link graph.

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
- Declares 1 target(s), which is the main build-time assertion surface.
