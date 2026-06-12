# Research: sources/cmake/Tests/RunCMake/CMP0037/NEW-cond-package_source.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `file, add_custom_target, add_custom_target` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `file()`, `add_custom_target()` Named artifacts: `/CPackSourceConfig.cmake`

## Control Flow
The active steps are mostly side effects from `file()`, `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/CPackSourceConfig.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
