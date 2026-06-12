# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/CMP0138-OLD-stderr.txt

## Purpose
This text artifact is part of the `CheckIPOSupported` RunCMake test family and exists to pin an expected tool output or harness status.

## Important APIs/Data Structures
The relevant data structure is the raw line-oriented text payload consumed by the matching RunCMake scenario.

## Control Flow
The file itself has no control flow; the harness reads it as expected output, result status, or diagnostic transcript.

## Dependencies
Sibling variants with the same stem: CMP0138-OLD-stdout.txt, CMP0138-OLD.cmake.

## Integration Points
It integrates as a golden text sidecar in `sources/cmake/Tests/RunCMake/CheckIPOSupported`, usually alongside a scenario script and possibly `-result.txt`, `-stdout.txt`, or `-stderr.txt` siblings.

## Risks
Text expectations are brittle: small wording changes, path formatting differences, or tool-version churn can fail the test even when the underlying behavior is still acceptable.

## Test/Build Signals
The artifact is a golden text expectation consumed by the RunCMake harness to validate one narrow behavior. Representative content: ^CMake Warning \(deprecated\) at CMP0138-OLD\.cmake:[0-9]+ \(cmake_policy\): The OLD behavior for policy CMP0138 will be removed from a future version of CMake\.
