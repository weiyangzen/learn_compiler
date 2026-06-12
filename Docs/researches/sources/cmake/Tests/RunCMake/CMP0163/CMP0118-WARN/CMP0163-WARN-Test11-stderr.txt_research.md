# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-WARN/CMP0163-WARN-Test11-stderr.txt

## Purpose
This file is the expected `stderr` fixture for the RunCMake case `CMP0163-WARN-Test11`. It defines the observable signal that the harness should match after configuring or building the associated test scenario.

## Important APIs/Data Structures
The fixture is regex-oriented and anchors the expected diagnostic text. Leading signals: ^((CMake Warning \(policy\) at subdir-Common-Test11/CMakeLists\.txt:[0-9]+ \(set_property\):; Policy CMP0118 is not set: GENERATED sources may be used across directories; without manual marking\.  Run "cmake --help-po... The main data structure is the expected output payload for `CMP0163-WARN-Test11.cmake`, interpreted by the RunCMake comparison layer rather than by CMake language execution.

## Control Flow
There is no executable control flow in this fixture. The surrounding RunCMake harness reads the file after the case runs and performs a stream/status comparison against the actual output.

## Dependencies
This file depends on the sibling case script `CMP0163-WARN-Test11.cmake`, the generic `RunCMake` comparison machinery from CMake’s test suite.

## Integration Points
RunCMake associates this fixture with the `CMP0163-WARN-Test11` case name and compares it against the captured process stream or result code for that case. Related sibling artifacts: `CMP0163-WARN-Test11.cmake`.

## Risks
The expectation can become brittle if CMake changes wording, path formatting, line numbers, or the exact stream used for a diagnostic. The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
The primary signal is the expected `stderr` payload stored in this file. A passing test means the harness observed content compatible with this fixture and with any sibling stream fixtures for the same case.
