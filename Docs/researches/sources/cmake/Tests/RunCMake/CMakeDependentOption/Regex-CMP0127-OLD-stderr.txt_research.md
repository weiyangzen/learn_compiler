# Research: sources/cmake/Tests/RunCMake/CMakeDependentOption/Regex-CMP0127-OLD-stderr.txt

## Purpose
This file is the expected `stderr` fixture for the RunCMake case `Regex-CMP0127-OLD`. It defines the observable signal that the harness should match after configuring or building the associated test scenario.

## Important APIs/Data Structures
The fixture is regex-oriented and anchors the expected diagnostic text. Leading signals: ^CMake Warning \(deprecated\) at [^; ]*/Tests/RunCMake/CMakeDependentOption/Regex-CMP0127-OLD\.cmake:[0-9]+ \(cmake_policy\):; The OLD behavior for policy CMP0127 will be removed from a future version The main data structure is the expected output payload for `Regex-CMP0127-OLD.cmake`, interpreted by the RunCMake comparison layer rather than by CMake language execution.

## Control Flow
There is no executable control flow in this fixture. The surrounding RunCMake harness reads the file after the case runs and performs a stream/status comparison against the actual output.

## Dependencies
This file depends on the sibling case script `Regex-CMP0127-OLD.cmake`, the directory driver `RunCMakeTest.cmake`, the generic `RunCMake` comparison machinery from CMake’s test suite.

## Integration Points
RunCMake associates this fixture with the `Regex-CMP0127-OLD` case name and compares it against the captured process stream or result code for that case. Related sibling artifacts: `Regex-CMP0127-OLD.cmake`.

## Risks
The expectation can become brittle if CMake changes wording, path formatting, line numbers, or the exact stream used for a diagnostic. The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
The primary signal is the expected `stderr` payload stored in this file. A passing test means the harness observed content compatible with this fixture and with any sibling stream fixtures for the same case.
