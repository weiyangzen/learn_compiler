# Research: sources/cmake/Tests/RunCMake/CMP0065/BuildTargetInSubProject.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `function, try_compile, if` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Defined helpers: `BuildTargetInSubProject()` Primary commands: `function()`, `try_compile()`, `if()`, `message()`, `elseif()`, `endif()`, `endfunction()`

## Control Flow
Execution enters through helper definitions such as `BuildTargetInSubProject()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, `elseif`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Within the allowed subset, it is referenced by `NEWBad.cmake`, `NEWGood.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
