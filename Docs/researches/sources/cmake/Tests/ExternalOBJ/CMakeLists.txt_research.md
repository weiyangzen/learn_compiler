# Research: sources/cmake/Tests/ExternalOBJ/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `ExternalOBJ` by declaring targets such as ExternalOBJ, ExternalOBJ2 and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `if()`
- `set()`
- `endif()`
- `try_compile()`
- `message()`
- `else()`
- target `ExternalOBJ` from `executable.cxx`
- target `ExternalOBJ2` from `executable.cxx`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `if()`, `execute_process()`, `set()`, `endif()`with control decisions around `if()`, `try_compile()`, `add_custom_command()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- subdirectory `Sub`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- Probe-style configuration can become toolchain-sensitive because success depends on host compiler behavior, not just script syntax.

## Test/Build Signals
- Declares 2 target(s), which is the main build-time assertion surface.
- Uses `try_compile()`, so configure-time compiler success/failure is itself a test result.
