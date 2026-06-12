# Research: sources/cmake/Tests/RunCMake/CMP0116/CMP0116-Mixed.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `add_custom_command, cmake_policy, add_custom_command` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `add_custom_command()`, `cmake_policy()`, `add_custom_target()` Named artifacts: `  OUTPUT warn.txt`, ` -E touch warn.txt`, `  OUTPUT old.txt`, ` -E touch old.txt`, `  OUTPUT new.txt`, ` -E touch new.txt`

## Control Flow
The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `OUTPUT warn.txt`, `-E touch warn.txt`, `OUTPUT old.txt`, `-E touch old.txt`, `OUTPUT new.txt`, `-E touch new.txt`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `add_custom_command()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
