# Research: sources/cmake/Tests/RunCMake/CMP0187/CMP0187-NEW-CMP0115-OLD.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0187`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_policy`, `include`. Important variables/properties: `CMP0115`, `CMP0187`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(CMP0187.cmake)`.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic. Related sibling artifacts: `CMP0187-NEW-CMP0115-OLD-stderr.txt`, `CMP0187-NEW-CMP0115-OLD-build-result.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `CMP0187-NEW-CMP0115-OLD-stderr.txt`, `CMP0187-NEW-CMP0115-OLD-build-result.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
