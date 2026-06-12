# Research: sources/cmake/Tests/Dependency/Exec2/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Exec2` by declaring targets such as exec2 and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `add_executable()`
- target `exec2` from `ExecMain.c`

## Control Flow
Configuration proceeds through `link_libraries()`, `add_executable()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Exec2/ExecMain.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 1 target(s), which is the main build-time assertion surface.
