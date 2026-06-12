# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-NEW-Test1b.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `cmake_policy, include` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `include()` Named artifacts: `CMP0118-Common-Test1b.cmake`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `include(CMP0118-Common-Test1b.cmake)`, `CMP0118-Common-Test1b.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
