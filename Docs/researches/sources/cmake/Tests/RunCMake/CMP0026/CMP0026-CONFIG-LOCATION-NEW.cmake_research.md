# Research: sources/cmake/Tests/RunCMake/CMP0026/CMP0026-CONFIG-LOCATION-NEW.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, cmake_policy, add_library` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `cmake_policy()`, `add_library()`, `get_target_property()` Named artifacts: `somelib empty.c`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `somelib empty.c`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
