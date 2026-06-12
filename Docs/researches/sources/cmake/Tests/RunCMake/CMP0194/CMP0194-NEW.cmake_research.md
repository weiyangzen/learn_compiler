# Research: sources/cmake/Tests/RunCMake/CMP0194/CMP0194-NEW.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0194`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_policy`, `include`. Important variables/properties: `CMP0194`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(CMP0194-common.cmake)`.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic. Related sibling artifacts: `CMP0194-NEW-result.txt`, `CMP0194-NEW-stderr.txt`, `CMP0194-NEW-stdout.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `CMP0194-NEW-result.txt`, `CMP0194-NEW-stderr.txt`, `CMP0194-NEW-stdout.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
