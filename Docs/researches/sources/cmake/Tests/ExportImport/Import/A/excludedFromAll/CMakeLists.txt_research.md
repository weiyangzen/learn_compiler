# Research: sources/cmake/Tests/ExportImport/Import/A/excludedFromAll/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `excludedFromAll` by declaring targets such as excludedFromAll and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `set()`
- `include()`
- `add_library()`
- target `excludedFromAll` (shared) from `excludedFromAll.cpp`

## Control Flow
Configuration proceeds through `set()`, `include()`, `add_library()`, `generate_export_header()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 1 target(s), which is the main build-time assertion surface.
