# Research: sources/cmake/Tests/RunCMake/CMAKE_MSVCIDE_RUN_PATH/CheckEnvironmentVar.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `set, add_custom_target` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `set()`, `add_custom_target()`

## Control Flow
The active steps are mostly side effects from `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
