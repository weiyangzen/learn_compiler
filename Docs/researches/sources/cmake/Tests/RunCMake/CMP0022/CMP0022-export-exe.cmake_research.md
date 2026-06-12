# Research: sources/cmake/Tests/RunCMake/CMP0022/CMP0022-export-exe.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, add_library, add_executable` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `add_library()`, `add_executable()`, `target_link_libraries()`, `export()` Named artifacts: `testLib empty_vs6_1.c`, `testExe empty_vs6_2.c`, `/cmp0022NEW-exe.cmake`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `testLib empty_vs6_1.c`, `testExe empty_vs6_2.c`, `/cmp0022NEW-exe.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_library()`, `add_executable()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
