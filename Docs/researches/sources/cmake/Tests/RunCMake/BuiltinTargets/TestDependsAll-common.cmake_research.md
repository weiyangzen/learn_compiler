# Research: sources/cmake/Tests/RunCMake/BuiltinTargets/TestDependsAll-common.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_testing, add_custom_target, add_test` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_testing()`, `add_custom_target()`, `add_test()` Named artifacts: ` -E touch custom-output.txt`

## Control Flow
The active steps are mostly side effects from `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `-E touch custom-output.txt`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
Within the allowed subset, it is referenced by `TestDependsAll-Default.cmake`, `TestDependsAll-No.cmake`, `TestDependsAll-Yes.cmake`.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
