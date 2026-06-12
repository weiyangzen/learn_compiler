# Research: sources/cmake/Tests/RunCMake/CMP0218/ExpectIgnore.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0218`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_diagnostic`, `if`, `message`, `endif`. Important variables/properties: `CMD_DEPRECATED`.

## Control Flow
Conditional branches gate behavior on policy, platform, or environment assumptions, allowing the same file to validate multiple execution paths.

## Dependencies
This file depends on the surrounding RunCMake directory setup and default CMake built-in commands.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic. Related sibling artifacts: `ExpectIgnore-stderr.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `ExpectIgnore-stderr.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
