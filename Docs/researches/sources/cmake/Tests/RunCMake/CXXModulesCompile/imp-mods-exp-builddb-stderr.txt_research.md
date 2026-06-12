# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/imp-mods-exp-builddb-stderr.txt

## Purpose
This text artifact is part of the `CXXModulesCompile` RunCMake test family and exists to pin an expected tool output or harness status.

## Important APIs/Data Structures
The relevant data structure is the raw line-oriented text payload consumed by the matching RunCMake scenario.

## Control Flow
The file itself has no control flow; the harness reads it as expected output, result status, or diagnostic transcript.

## Dependencies
Sibling variants with the same stem: imp-mods-exp-builddb-check.cmake.

## Integration Points
It integrates as a golden text sidecar in `sources/cmake/Tests/RunCMake/CXXModulesCompile`, usually alongside a scenario script and possibly `-result.txt`, `-stdout.txt`, or `-stderr.txt` siblings.

## Risks
Text expectations are brittle: small wording changes, path formatting differences, or tool-version churn can fail the test even when the underlying behavior is still acceptable.

## Test/Build Signals
The artifact is a golden text expectation consumed by the RunCMake harness to validate one narrow behavior. Representative content: CMake Warning \(experimental\) in CMakeLists\.txt: CMake's support for exporting build databases is experimental\.  It is meant only for experimentation and feedback to CMake developers\.
