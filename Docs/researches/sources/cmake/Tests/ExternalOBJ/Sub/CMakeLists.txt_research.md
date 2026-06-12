# Research: sources/cmake/Tests/ExternalOBJ/Sub/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Sub` by declaring targets such as ExternalOBJSub and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `set_property()`
- `add_executable()`
- target `ExternalOBJSub` from `../executable.cxx`

## Control Flow
Configuration proceeds through `set_property()`, `add_executable()`, `add_dependencies()`and culminates in target declarations that encode the expected compile/link graph.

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
- Declares 1 target(s), which is the main build-time assertion surface.
