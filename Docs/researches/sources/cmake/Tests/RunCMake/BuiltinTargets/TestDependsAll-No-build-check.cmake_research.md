# Research: sources/cmake/Tests/RunCMake/BuiltinTargets/TestDependsAll-No-build-check.cmake

## Purpose
This checker script validates post-build state by comparing generated artifacts, timestamps, or recorded variables against the test expectation.

## Important APIs/Data Structures
Primary commands: `if()`, `set()`, `endif()` Named artifacts: `/custom-output.txt`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
Dependencies visible in the file include `/custom-output.txt`, the external `RunCMake` test harness module.

## Integration Points
Within the allowed subset, it is referenced by `TestDependsAll-Default-build-check.cmake`.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
