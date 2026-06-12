# Research: sources/cmake/Tests/RunCMake/CMP0165/CMP0165-NEW.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0165`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_policy`, `enable_language`. Important variables/properties: `CMP0165`.

## Control Flow
The script executes top to bottom without custom looping; the test behavior comes from the order of CMake commands and the policy state in effect while they run.

## Dependencies
This file depends on a working toolchain for the enabled languages.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic. Related sibling artifacts: `CMP0165-NEW-result.txt`, `CMP0165-NEW-stderr.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `CMP0165-NEW-result.txt`, `CMP0165-NEW-stderr.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
