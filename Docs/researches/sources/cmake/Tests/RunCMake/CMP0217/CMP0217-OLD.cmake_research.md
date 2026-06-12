# Research: sources/cmake/Tests/RunCMake/CMP0217/CMP0217-OLD.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0217`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_policy`, `macro`, `endmacro`, `get_property`, `if`, `set`, `endif`. Important variables/properties: `CMP0217`, `FOO`, `RunCMake_TEST_FAILED`. Defined helpers: `FOO`.

## Control Flow
The file defines helper routines before invoking them, so evaluation is split between declaration time and later top-level calls. Conditional branches gate behavior on policy, platform, or environment assumptions, allowing the same file to validate multiple execution paths.

## Dependencies
This file depends on the shared `RunCMake` test harness.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
The file emits direct configure-time signals through CMake messages or property/diagnostic checks, so success depends on those checks remaining aligned with the current CMake implementation.
