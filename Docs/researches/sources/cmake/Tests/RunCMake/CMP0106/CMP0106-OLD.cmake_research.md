# Research: sources/cmake/Tests/RunCMake/CMP0106/CMP0106-OLD.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `cmake_policy, set, include` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `set()`, `include()`, `if()`, `message()`, `endif()` Named artifacts: `CMP0106-Common.cmake`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
Dependencies visible in the file include `include(CMP0106-Common.cmake)`, `CMP0106-Common.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
