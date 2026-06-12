# Research: sources/cmake/Tests/RunCMake/CMP0163/subdir-Common-Test13/CMakeLists.txt

## Purpose
This file is the expected `build-stdout` fixture for the RunCMake case `CMakeLists.txt`. It defines the observable signal that the harness should match after configuring or building the associated test scenario.

## Important APIs/Data Structures
The fixture is regex-oriented and anchors the expected diagnostic text. Leading signals: # Note: Target "custom4" was not created in this directory, so setting this build-event will fail!; add_custom_command(TARGET custom4 PRE_BUILD; COMMAND ${CMAKE_COMMAND} -E copy "${CMAKE_CURRENT_SOURCE_DIR}/Source.txt...

## Control Flow
There is no executable control flow in this fixture. The surrounding RunCMake harness reads the file after the case runs and performs a stream/status comparison against the actual output.

## Dependencies
This file depends on the generic `RunCMake` comparison machinery from CMake’s test suite.

## Integration Points
RunCMake associates this fixture with the `CMakeLists.txt` case name and compares it against the captured process stream or result code for that case.

## Risks
The expectation can become brittle if CMake changes wording, path formatting, line numbers, or the exact stream used for a diagnostic. The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The primary signal is the expected `stdout` payload stored in this file. A passing test means the harness observed content compatible with this fixture and with any sibling stream fixtures for the same case.
