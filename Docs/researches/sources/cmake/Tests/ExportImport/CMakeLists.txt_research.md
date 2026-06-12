# Research: sources/cmake/Tests/ExportImport/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `ExportImport` by declaring targets such as ExportImport and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `if()`
- `set()`
- `endif()`
- `add_custom_command()`
- `add_custom_target()`
- `set_property()`
- target `ExportImport` from `main.c`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `if()`, `set()`, `endif()`, `add_custom_command()`with control decisions around `if()`, `add_custom_command()`, `add_custom_target()`, `foreach()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/ExportImport/main.c`
- Touches sibling `sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCIES/main.c`
- Touches sibling `sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCY_SET/main.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 1 target(s), which is the main build-time assertion surface.
