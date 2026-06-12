# Research: sources/cmake/Tests/Dependency/Case3/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Case3` by declaring targets such as case3Foo1, case3Foo2, case3Bar and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `project()`
- `add_library()`
- `add_executable()`
- `target_link_libraries()`
- target `case3Foo1` (static) from `foo1.c`, `foo1b.c`
- target `case3Foo2` (static) from `foo2.c`
- target `case3Bar` from `bar.c`

## Control Flow
Configuration proceeds through `project()`, `add_library()`, `add_executable()`, `target_link_libraries()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `case3Foo1`
- link dependency `case3Foo2`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Case3/foo1.c`
- Touches sibling `sources/cmake/Tests/Dependency/Case3/foo1b.c`
- Touches sibling `sources/cmake/Tests/Dependency/Case3/foo2.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 3 target(s), which is the main build-time assertion surface.
