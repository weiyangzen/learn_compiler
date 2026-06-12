# Research: sources/cmake/Tests/RunCMake/BuiltinTargets/TestDependsAll-Yes.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `include, set` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `include()`, `set()` Named artifacts: `TestDependsAll-common.cmake`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `include(TestDependsAll-common.cmake)`, `TestDependsAll-common.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
