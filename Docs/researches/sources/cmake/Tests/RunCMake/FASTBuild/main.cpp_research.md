# Research: sources/cmake/Tests/RunCMake/FASTBuild/main.cpp

## Purpose
Provides the smallest executable entry point needed to exercise the surrounding CMake scenario. RunCMake suite for FASTBuild generator features including unity builds, compiler properties, and object/shared library handling. Representative cases: Unity1, Unity2, UnityBatchSize, UnityGroup, UnityIsolate, UnityIsolateFileSet.

## Important APIs/Data Structures
- Defined functions: `main`.

## Control Flow
Control flow is centered on `main`, typically returning a constant or delegating to one tiny helper so the build system feature under test remains the primary variable.

## Dependencies
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/FASTBuild/DisableCaching.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/DisableDistribution.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/ImportedObjectLib.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/InterfaceWithPrivateSource.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/SetCompilerProps.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/FASTBuild` rather than by the source file alone.

## Integration Points
- Integrated into the `FASTBuild` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
- A `main` fixture usually means the sibling CMake script builds an executable and asserts on configure/build or test behavior.
- Exported symbol set is intentionally small (main), which keeps golden outputs stable across toolchains.
