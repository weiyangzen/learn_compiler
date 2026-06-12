# Research: sources/cmake/Tests/Dependency/Two/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Two` by declaring targets such as Two, TwoCustom and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `add_library()`
- `target_link_libraries()`
- `add_custom_command()`
- `set_target_properties()`
- target `Two` from `TwoSrc.c`
- target `TwoCustom` from `TwoCustomSrc.c`, `${CMAKE_CURRENT_BINARY_DIR}/two-test.h`

## Control Flow
Configuration proceeds through `include_directories()`, `add_library()`, `target_link_libraries()`, `add_custom_command()`, `set_target_properties()`, `add_dependencies()`with control decisions around `add_custom_command()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `Three`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Two/TwoSrc.c`
- Touches sibling `sources/cmake/Tests/Dependency/Two/TwoCustomSrc.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 2 target(s), which is the main build-time assertion surface.
