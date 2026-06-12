# Research: sources/cmake/Tests/RunCMake/Emscripten/circular1.c

## Purpose
Implements a tiny fixture source used to create predictable target/link behavior inside the test suite. RunCMake suite for Emscripten platform behavior, try_run/enable_language handling, and linker feature mapping. Representative cases: ${case}, ${case}-build, ${test}-${subtest}-build, C-enable, C-WHOLE_ARCHIVE, C-CheckTypeSize.

## Important APIs/Data Structures
- Defined functions: `circular1`.

## Control Flow
Control flow is intentionally linear and local: helper functions return deterministic values to make link/runtime assertions stable.

## Dependencies
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/Emscripten/C-WHOLE_ARCHIVE.cmake`, `sources/cmake/Tests/RunCMake/Emscripten/C-lib-circular.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/Emscripten` rather than by the source file alone.

## Integration Points
- Integrated into the `Emscripten` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
- Exported symbol set is intentionally small (circular1), which keeps golden outputs stable across toolchains.
