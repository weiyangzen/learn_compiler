# Research: sources/cmake/Tests/RunCMake/CMP0218/CMP0218-OLD.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0218`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_diagnostic`, `cmake_policy`, `set`, `message`. Important variables/properties: `CMD_DEPRECATED`, `CMP0066`, `CMP0155`, `CMP0218`, `CMP0152`, `CMP0153`, `CMAKE_ERROR_DEPRECATED`.

## Control Flow
The script executes top to bottom without custom looping; the test behavior comes from the order of CMake commands and the policy state in effect while they run.

## Dependencies
This file depends on the surrounding RunCMake directory setup and default CMake built-in commands.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic. Related sibling artifacts: `CMP0218-OLD-result.txt`, `CMP0218-OLD-stderr.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `CMP0218-OLD-result.txt`, `CMP0218-OLD-stderr.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
