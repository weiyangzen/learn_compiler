# Research: sources/cmake/Tests/RunCMake/BuildDepends/CustomCommandDepends-BadArgs.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, add_custom_command, add_custom_target` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `add_custom_command()`, `add_custom_target()` Named artifacts: `OUTPUT main.c`, `  DEPFILE main.c`, `  IMPLICIT_DEPENDS C main.c.in`, `main.c.in`, `main.c`, `/GenerateDepFile.cmake`

## Control Flow
The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `OUTPUT main.c`, `DEPFILE main.c`, `IMPLICIT_DEPENDS C main.c.in`, `main.c.in`, `main.c`, `/GenerateDepFile.cmake`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_custom_command()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
