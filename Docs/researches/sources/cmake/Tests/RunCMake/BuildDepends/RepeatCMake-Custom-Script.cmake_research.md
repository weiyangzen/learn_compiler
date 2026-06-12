# Research: sources/cmake/Tests/RunCMake/BuildDepends/RepeatCMake-Custom-Script.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `if, message, endif` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `if()`, `message()`, `endif()`, `file()` Named artifacts: `/out.txt`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/out.txt`.

## Integration Points
Within the allowed subset, it is referenced by `RepeatCMake-Custom.cmake`.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
