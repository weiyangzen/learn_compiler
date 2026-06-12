# Research: sources/cmake/Tests/RunCMake/BuildDepends/MakeCustomIncludes.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `add_custom_command, add_custom_target, set_property` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `add_custom_command()`, `add_custom_target()`, `set_property()`, `file()`, `set()` Named artifacts: `  OUTPUT output.c`, `/MakeCustomIncludes.cxx output.c`, `/MakeCustomIncludes.c`, `generate ALL DEPENDS output.c`, `/output.c`

## Control Flow
The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `OUTPUT output.c`, `/MakeCustomIncludes.cxx output.c`, `/MakeCustomIncludes.c`, `generate ALL DEPENDS output.c`, `/output.c`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `add_custom_command()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
