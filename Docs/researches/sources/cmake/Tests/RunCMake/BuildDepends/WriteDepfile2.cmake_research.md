# Research: sources/cmake/Tests/RunCMake/BuildDepends/WriteDepfile2.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `file, string, string` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `file()`, `string()`

## Control Flow
The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Within the allowed subset, it is referenced by `CustomCommandDepfile.cmake`.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
