# Research: sources/cmake/Tests/RunCMake/CMakeListFileName/cant-change-file-stderr.txt

## Purpose
This file is the expected `stderr` fixture for the RunCMake case `cant-change-file`. It defines the observable signal that the harness should match after configuring or building the associated test scenario.

## Important APIs/Data Structures
The fixture is regex-oriented and anchors the expected diagnostic text. Leading signals: CMake Error: CMakeLists filename : \"another\.cmake\"; Does not match the previous: \"other\.cmake\"; Either remove the CMakeCache\.txt file and CMakeFiles directory or choose a different binary directory\.

## Control Flow
There is no executable control flow in this fixture. The surrounding RunCMake harness reads the file after the case runs and performs a stream/status comparison against the actual output.

## Dependencies
This file depends on the directory driver `RunCMakeTest.cmake`, the generic `RunCMake` comparison machinery from CMake’s test suite.

## Integration Points
RunCMake associates this fixture with the `cant-change-file` case name and compares it against the captured process stream or result code for that case.

## Risks
The expectation can become brittle if CMake changes wording, path formatting, line numbers, or the exact stream used for a diagnostic.

## Test/Build Signals
The primary signal is the expected `stderr` payload stored in this file. A passing test means the harness observed content compatible with this fixture and with any sibling stream fixtures for the same case.
