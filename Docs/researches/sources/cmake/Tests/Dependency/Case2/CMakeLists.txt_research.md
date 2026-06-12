# Research: sources/cmake/Tests/Dependency/Case2/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Case2` by declaring targets such as case2Foo1, case2Foo2, case2Foo3, case2Bar1 and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `project()`
- `add_library()`
- `target_link_libraries()`
- `set_property()`
- `add_executable()`
- target `case2Foo1` (static) from `foo1.c`, `foo1b.c`, `foo1c.c`
- target `case2Foo2` (static) from `foo2.c`, `foo2b.c`, `foo2c.c`
- target `case2Foo3` (static) from `foo3.c`, `foo3b.c`, `foo3c.c`
- target `case2Bar1` (static) from `bar1.c`
- target `case2Bar2` (static) from `bar2.c`

## Control Flow
Configuration proceeds through `project()`, `add_library()`, `target_link_libraries()`, `set_property()`, `add_executable()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `case2Foo2`
- link dependency `case2Foo3`
- link dependency `case2Foo1`
- link dependency `case2Bar2`
- link dependency `case2Bar3`
- link dependency `case2Bar1`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Case2/foo1.c`
- Touches sibling `sources/cmake/Tests/Dependency/Case2/foo1b.c`
- Touches sibling `sources/cmake/Tests/Dependency/Case2/foo1c.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 7 target(s), which is the main build-time assertion surface.
