# Research: sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSizeMissingResultVariable-stderr.txt

## Purpose
This text artifact is part of the `CheckModules` RunCMake test family and exists to pin an expected tool output or harness status.

## Important APIs/Data Structures
The relevant data structure is the raw line-oriented text payload consumed by the matching RunCMake scenario.

## Control Flow
The file itself has no control flow; the harness reads it as expected output, result status, or diagnostic transcript.

## Dependencies
Sibling variants with the same stem: CheckTypeSizeMissingResultVariable-result.txt, CheckTypeSizeMissingResultVariable.cmake.

## Integration Points
It integrates as a golden text sidecar in `sources/cmake/Tests/RunCMake/CheckModules`, usually alongside a scenario script and possibly `-result.txt`, `-stdout.txt`, or `-stderr.txt` siblings.

## Risks
Text expectations are brittle: small wording changes, path formatting differences, or tool-version churn can fail the test even when the underlying behavior is still acceptable.

## Test/Build Signals
The artifact captures expected failure diagnostics from the harness; it documents the exact wording the test uses to prove argument validation or feature rejection paths. Representative content: CMake Error at .*/Modules/CheckTypeSize\.cmake:[0-9]+ \(message\): Missing argument: RESULT_VARIABLE argument requires a value
