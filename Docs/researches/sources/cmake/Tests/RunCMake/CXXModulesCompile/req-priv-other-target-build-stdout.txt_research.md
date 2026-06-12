# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target-build-stdout.txt

## Purpose
This text artifact is part of the `CXXModulesCompile` RunCMake test family and exists to pin an expected tool output or harness status.

## Important APIs/Data Structures
The relevant data structure is the raw line-oriented text payload consumed by the matching RunCMake scenario.

## Control Flow
The file itself has no control flow; the harness reads it as expected output, result status, or diagnostic transcript.

## Dependencies
Sibling variants with the same stem: req-priv-other-target-build-result.txt.

## Integration Points
It integrates as a golden text sidecar in `sources/cmake/Tests/RunCMake/CXXModulesCompile`, usually alongside a scenario script and possibly `-result.txt`, `-stdout.txt`, or `-stderr.txt` siblings.

## Risks
Text expectations are brittle: small wording changes, path formatting differences, or tool-version churn can fail the test even when the underlying behavior is still acceptable.

## Test/Build Signals
The artifact is a golden text expectation consumed by the RunCMake harness to validate one narrow behavior. Representative content: ((Ninja generators)?(Unable to use module 'lib\.priv' as it is 'PRIVATE' and therefore not accessible outside of its owning target\.))
