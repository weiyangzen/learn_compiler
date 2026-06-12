# Research: sources/cmake/Tests/RunCMake/CMP0173/CMP0173-NEW-stderr.txt

## Purpose
This file is the expected `stderr` fixture for the RunCMake case `CMP0173-NEW`. It defines the observable signal that the harness should match after configuring or building the associated test scenario.

## Important APIs/Data Structures
The fixture is regex-oriented and anchors the expected diagnostic text. Leading signals: CMake Error at .*/Modules/CMakeFindFrameworks\.cmake:[0-9]+ \(message\):; CMakeFindFrameworks\.cmake is not maintained and lacks support for more; recent framework handling\.  It will be removed in a future version of The main data structure is the expected output payload for `CMP0173-NEW.cmake`, interpreted by the RunCMake comparison layer rather than by CMake language execution.

## Control Flow
There is no executable control flow in this fixture. The surrounding RunCMake harness reads the file after the case runs and performs a stream/status comparison against the actual output.

## Dependencies
This file depends on the sibling case script `CMP0173-NEW.cmake`, the directory driver `RunCMakeTest.cmake`, the generic `RunCMake` comparison machinery from CMake’s test suite.

## Integration Points
RunCMake associates this fixture with the `CMP0173-NEW` case name and compares it against the captured process stream or result code for that case. Related sibling artifacts: `CMP0173-NEW.cmake`.

## Risks
The expectation can become brittle if CMake changes wording, path formatting, line numbers, or the exact stream used for a diagnostic. The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The primary signal is the expected `stderr` payload stored in this file. A passing test means the harness observed content compatible with this fixture and with any sibling stream fixtures for the same case.
