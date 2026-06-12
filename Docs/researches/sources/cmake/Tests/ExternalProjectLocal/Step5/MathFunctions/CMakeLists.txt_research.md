# Research: sources/cmake/Tests/ExternalProjectLocal/Step5/MathFunctions/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `MathFunctions` by declaring targets such as MathFunctions, MakeTable and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `add_executable()`
- `add_custom_command()`
- `add_library()`
- `install()`
- target `MathFunctions` from `mysqrt.cxx`, `${CMAKE_CURRENT_BINARY_DIR}/Table.h`
- target `MakeTable` from `MakeTable.cxx`

## Control Flow
Configuration proceeds through `include_directories()`, `add_executable()`, `add_custom_command()`, `add_library()`, `install()`with control decisions around `add_custom_command()`, `install()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExternalProjectLocal/Step1Patch.cmake`
- Touches sibling `sources/cmake/Tests/ExternalProjectLocal/Step5/MathFunctions/MathFunctions.h`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 2 target(s), which is the main build-time assertion surface.
