# Research: sources/cmake/Tests/RunCMake/CMakeListFileName/cant-change-file-result.txt

## Purpose
This file is the expected `result` fixture for the RunCMake case `cant-change-file`. It defines the observable signal that the harness should match after configuring or building the associated test scenario.

## Important APIs/Data Structures
The file stores a scalar expected status value `1` for the harness to compare directly.

## Control Flow
There is no executable control flow in this fixture. The surrounding RunCMake harness reads the file after the case runs and performs a stream/status comparison against the actual output.

## Dependencies
This file depends on the directory driver `RunCMakeTest.cmake`, the generic `RunCMake` comparison machinery from CMake’s test suite.

## Integration Points
RunCMake associates this fixture with the `cant-change-file` case name and compares it against the captured process stream or result code for that case.

## Risks
The expectation can become brittle if CMake changes wording, path formatting, line numbers, or the exact stream used for a diagnostic.

## Test/Build Signals
The primary signal is the expected `result code` payload stored in this file. A passing test means the harness observed content compatible with this fixture and with any sibling stream fixtures for the same case.
