# Research: sources/cmake/Tests/RunCMake/CMakeDependentOption/Regex-CMP0127-OLD.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0127`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `include`, `cmake_policy`, `set`, `cmake_dependent_option`, `message`. Important variables/properties: `CMP0127`, `FOO`, `USE_FOO`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(CMakeDependentOption)`, the `CMakeDependentOption` module.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic. Related sibling artifacts: `Regex-CMP0127-OLD-stderr.txt`, `Regex-CMP0127-OLD-stdout.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `Regex-CMP0127-OLD-stderr.txt`, `Regex-CMP0127-OLD-stdout.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
