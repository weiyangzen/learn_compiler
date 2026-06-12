# Research: sources/cmake/Tests/RunCMake/CMP0173/CMP0173-common.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0173`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `include`, `if`, `message`, `endif`. Important variables/properties: `CMAKE_ROOT`.

## Control Flow
Conditional branches gate behavior on policy, platform, or environment assumptions, allowing the same file to validate multiple execution paths. Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(CMakeFindFrameworks OPTIONAL RESULT_VARIABLE found)`, `include(${CMAKE_ROOT}/Modules/CMakeFindFrameworks.cmake)`.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file emits direct configure-time signals through CMake messages or property/diagnostic checks, so success depends on those checks remaining aligned with the current CMake implementation.
