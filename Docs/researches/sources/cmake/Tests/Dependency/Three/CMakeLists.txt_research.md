# Research: sources/cmake/Tests/Dependency/Three/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Three` by declaring targets such as Three and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `add_library()`
- `target_link_libraries()`
- target `Three` from `ThreeSrc.c`

## Control Flow
Configuration proceeds through `add_library()`, `target_link_libraries()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `One`
- link dependency `Four`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/Dependency/Three/ThreeSrc.c`

## Risks
- The artifact is intentionally tiny, which is good for isolation but means failures often reflect surrounding CMake wiring rather than the file itself.

## Test/Build Signals
- Declares 1 target(s), which is the main build-time assertion surface.
