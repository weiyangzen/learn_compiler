# Research: sources/cmake/Tests/Dependency/Six/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Six` by declaring targets such as SixA, SixB and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `add_library()`
- `target_link_libraries()`
- target `SixA` from `SixASrc.c`
- target `SixB` from `SixBSrc.c`

## Control Flow
Configuration proceeds through `link_libraries()`, `add_library()`, `target_link_libraries()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `Four`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Six/SixASrc.c`
- Touches sibling `sources/cmake/Tests/Dependency/Six/SixBSrc.c`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Declares 2 target(s), which is the main build-time assertion surface.
