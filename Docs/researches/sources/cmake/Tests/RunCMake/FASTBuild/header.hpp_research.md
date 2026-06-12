# Research: sources/cmake/Tests/RunCMake/FASTBuild/header.hpp

## Purpose
Declares the small interface shared by sibling fixture sources. RunCMake suite for FASTBuild generator features including unity builds, compiler properties, and object/shared library handling. Representative cases: Unity1, Unity2, UnityBatchSize, UnityGroup, UnityIsolate, UnityIsolateFileSet.

## Important APIs/Data Structures
- The file exposes only trivial fixture-level symbols.

## Control Flow
The file is declarative or too small to contain meaningful branching; its role is structural within the build graph.

## Dependencies
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/FASTBuild/InterfaceWithPrivateSource.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/some_source_file_1.cpp`, `sources/cmake/Tests/RunCMake/FASTBuild/some_source_file_2.cpp`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/FASTBuild` rather than by the source file alone.

## Integration Points
- Header placement indicates consumption by sibling implementation files and by target `FILE_SET` or include-directory assertions in the suite.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.
- Header-only expectations are sensitive to include-path and file-set metadata mistakes rather than runtime logic defects.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
