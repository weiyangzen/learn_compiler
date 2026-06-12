# Research: sources/cmake/Tests/RunCMake/CMP0055/CMP0055-NEW-Reject-Arguments.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `foreach, break, endforeach` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `foreach()`, `break()`, `endforeach()`

## Control Flow
Branching is driven by CMake conditionals like `foreach`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
