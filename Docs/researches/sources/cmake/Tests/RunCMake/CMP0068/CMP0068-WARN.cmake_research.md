# Research: sources/cmake/Tests/RunCMake/CMP0068/CMP0068-WARN.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `add_library, add_library, add_library` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `add_library()`, `set_target_properties()` Named artifacts: `foo SHARED empty.c`, `foo-static STATIC empty.c`, `foo2 SHARED empty.c`, `foo3 SHARED empty.c`, `foo4 SHARED empty.c`, `foo5 SHARED empty.c`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `foo SHARED empty.c`, `foo-static STATIC empty.c`, `foo2 SHARED empty.c`, `foo3 SHARED empty.c`, `foo4 SHARED empty.c`, `foo5 SHARED empty.c`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
