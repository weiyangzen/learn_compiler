# Research: sources/cmake/Tests/RunCMake/BundleUtilities/CMP0080-COMMAND.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `if, cmake_policy, endif` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `if()`, `cmake_policy()`, `endif()`, `include()`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
Dependencies visible in the file include `include(BundleUtilities)`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
