# Research: sources/cmake/Tests/RunCMake/BuiltinTargets/TestDependsAll-Yes-build-check.cmake

## Purpose
This checker script validates post-build state by comparing generated artifacts, timestamps, or recorded variables against the test expectation.

## Important APIs/Data Structures
Primary commands: `if()`, `set()`, `endif()` Named artifacts: `/custom-output.txt`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
Dependencies visible in the file include `/custom-output.txt`, the external `RunCMake` test harness module.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
