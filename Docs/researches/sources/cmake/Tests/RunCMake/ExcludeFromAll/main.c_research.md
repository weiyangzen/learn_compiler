# Research: sources/cmake/Tests/RunCMake/ExcludeFromAll/main.c

## Purpose
Provides the smallest executable entry point needed to exercise the surrounding CMake scenario. RunCMake suite checking EXCLUDE_FROM_ALL semantics and generator constraints. Representative cases: ${case}, ${case}-build, error-on-mixed-config.

## Important APIs/Data Structures
- Defined functions: `main`.

## Control Flow
Control flow is centered on `main`, typically returning a constant or delegating to one tiny helper so the build system feature under test remains the primary variable.

## Dependencies
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/ExcludeFromAll/error-on-mixed-config.cmake`, `sources/cmake/Tests/RunCMake/ExcludeFromAll/single-config.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/ExcludeFromAll` rather than by the source file alone.

## Integration Points
- Integrated into the `ExcludeFromAll` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
- A `main` fixture usually means the sibling CMake script builds an executable and asserts on configure/build or test behavior.
- Exported symbol set is intentionally small (main), which keeps golden outputs stable across toolchains.
