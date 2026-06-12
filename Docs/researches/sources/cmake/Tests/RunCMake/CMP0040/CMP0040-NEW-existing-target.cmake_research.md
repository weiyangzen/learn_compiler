# Research: sources/cmake/Tests/RunCMake/CMP0040/CMP0040-NEW-existing-target.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `add_library, add_custom_command` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `add_library()`, `add_custom_command()` Named artifacts: `foobar empty.c`

## Control Flow
The active steps are mostly side effects from `add_custom_command()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `foobar empty.c`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_library()`, `add_custom_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
