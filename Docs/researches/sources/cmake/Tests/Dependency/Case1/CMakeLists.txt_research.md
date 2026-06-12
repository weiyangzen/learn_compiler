# Research: sources/cmake/Tests/Dependency/Case1/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Case1` by declaring targets such as case1a, case1b, case1c, case1d and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `project()`
- `add_library()`
- `target_link_libraries()`
- `add_executable()`
- target `case1a` (static) from `a.c`
- target `case1b` (static) from `b.c`, `b2.c`
- target `case1c` (static) from `c.c`, `c2.c`
- target `case1d` (static) from `d.c`
- target `hello` from `main.c`

## Control Flow
Configuration proceeds through `project()`, `add_library()`, `target_link_libraries()`, `add_executable()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `case1a`
- link dependency `case1b`
- link dependency `case1c`
- link dependency `case1d`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Case1/a.c`
- Touches sibling `sources/cmake/Tests/Dependency/Case1/b.c`
- Touches sibling `sources/cmake/Tests/Dependency/Case1/b2.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 5 target(s), which is the main build-time assertion surface.
