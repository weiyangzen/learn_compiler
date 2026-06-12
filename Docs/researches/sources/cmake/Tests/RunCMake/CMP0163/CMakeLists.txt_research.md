# Research: sources/cmake/Tests/RunCMake/CMP0163/CMakeLists.txt

## Purpose
This file is the expected `build-stdout` fixture for the RunCMake case `CMakeLists.txt`. It defines the observable signal that the harness should match after configuring or building the associated test scenario.

## Important APIs/Data Structures
The fixture is regex-oriented and anchors the expected diagnostic text. Leading signals: cmake_minimum_required(VERSION 3.19)  # Must be older than 3.20 in order to also not set CMP0118!; cmake_policy(SET CMP0115 NEW)  # CMP0115 is correct here (for reducing error-output)!; project(${RunCMake_TEST} NONE)

## Control Flow
There is no executable control flow in this fixture. The surrounding RunCMake harness reads the file after the case runs and performs a stream/status comparison against the actual output.

## Dependencies
This file depends on the directory driver `RunCMakeTest.cmake`, the generic `RunCMake` comparison machinery from CMake’s test suite.

## Integration Points
RunCMake associates this fixture with the `CMakeLists.txt` case name and compares it against the captured process stream or result code for that case.

## Risks
The expectation can become brittle if CMake changes wording, path formatting, line numbers, or the exact stream used for a diagnostic. The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
The primary signal is the expected `stdout` payload stored in this file. A passing test means the harness observed content compatible with this fixture and with any sibling stream fixtures for the same case.
