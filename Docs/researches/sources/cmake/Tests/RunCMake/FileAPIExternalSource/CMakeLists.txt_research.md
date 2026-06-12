# Research: sources/cmake/Tests/RunCMake/FileAPIExternalSource/CMakeLists.txt

## Purpose
Captures expected command output for the `FileAPIExternalSource` test case, serving as a stable oracle for the harness.

## Important APIs/Data Structures
The important structure is the captured output text, whose exact lines act as the expected result consumed by the surrounding check script or RunCMake harness.

## Control Flow
There is no executable control flow; the harness consumes this text as an oracle when comparing stdout/stderr/result output from a paired test case.

## Dependencies
Dependencies are the surrounding listed fixture files in the same subtree.

## Integration Points
## Integration points
matched against emitted stdout/stderr/result text by the RunCMake expectation machinery.

## Risks
Primary risks are diagnostic wording is brittle across policy, platform, or formatting changes.

## Test/Build Signals
## Test/build signals
validated indirectly through the surrounding RunCMake suite.
