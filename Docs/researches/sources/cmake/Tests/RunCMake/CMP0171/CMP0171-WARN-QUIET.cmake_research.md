# Research: sources/cmake/Tests/RunCMake/CMP0171/CMP0171-WARN-QUIET.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0171`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `add_subdirectory`. Important variables/properties: `CMP0171`.

## Control Flow
Top-level processing delegates part of the scenario to a subdirectory, then the parent continues with assertions that observe cross-directory state.

## Dependencies
This file depends on `add_subdirectory(CMP0171-WARN-QUIET)`.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file relies on the enclosing RunCMake case to determine whether configuration or build completed as expected.
