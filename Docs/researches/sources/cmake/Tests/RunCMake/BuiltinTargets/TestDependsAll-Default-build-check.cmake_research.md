# Research: sources/cmake/Tests/RunCMake/BuiltinTargets/TestDependsAll-Default-build-check.cmake

## Purpose
This checker script validates post-build state by comparing generated artifacts, timestamps, or recorded variables against the test expectation.

## Important APIs/Data Structures
Primary commands: `include()` Named artifacts: `/TestDependsAll-No-build-check.cmake`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `include(${CMAKE_CURRENT_LIST_DIR}/TestDependsAll-No-build-check.cmake)`, `/TestDependsAll-No-build-check.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
