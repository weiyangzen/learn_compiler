# Research: sources/cmake/Tests/RunCMake/CMP0194/CMP0194-common.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0194`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `enable_language`, `unset`. Important variables/properties: `PATH`, `ASM`.

## Control Flow
The script executes top to bottom without custom looping; the test behavior comes from the order of CMake commands and the policy state in effect while they run.

## Dependencies
This file depends on a working toolchain for the enabled languages.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Toolchain and host-environment differences are material; the case intentionally manipulates PATH and language enablement, which can behave differently across platforms and compiler versions.

## Test/Build Signals
The file relies on the enclosing RunCMake case to determine whether configuration or build completed as expected.
