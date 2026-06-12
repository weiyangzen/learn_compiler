# Research: sources/cmake/Tests/RunCMake/CMP0022/CMP0022-install-export.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, add_library, add_library` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `add_library()`, `set_property()`, `install()` Named artifacts: `cmp0022NEW SHARED empty_vs6_1.c`, `testLib SHARED empty_vs6_2.c`, `EXPORT exp FILE expTargets.cmake`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `cmp0022NEW SHARED empty_vs6_1.c`, `testLib SHARED empty_vs6_2.c`, `EXPORT exp FILE expTargets.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
