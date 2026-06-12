# Research: sources/cmake/Tests/Dependency/Case4/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Case4` by declaring targets such as case4Foo, case4Bar and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `project()`
- `add_library()`
- `target_link_libraries()`
- `add_executable()`
- target `case4Foo` (static) from `foo.c`
- target `case4Bar` from `bar.c`

## Control Flow
Configuration proceeds through `project()`, `add_library()`, `target_link_libraries()`, `add_executable()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `case4Bar`
- link dependency `case4Foo`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Case4/foo.c`
- Touches sibling `sources/cmake/Tests/Dependency/Case4/bar.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 2 target(s), which is the main build-time assertion surface.
