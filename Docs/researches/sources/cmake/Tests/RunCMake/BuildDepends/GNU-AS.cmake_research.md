# Research: sources/cmake/Tests/RunCMake/BuildDepends/GNU-AS.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, message, add_library` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `message()`, `add_library()`, `target_include_directories()`, `target_compile_definitions()`, `file()`, `set()` Named artifacts: `gnu_as STATIC gnu_as.s`, `/gnu_as.in`

## Control Flow
The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `gnu_as STATIC gnu_as.s`, `/gnu_as.in`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
