# Research: sources/cmake/Tests/RunCMake/CMP0212/subdir/CMP0212-NEW.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0212`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_policy`, `include`, `add_executable`, `set_target_properties`. Important variables/properties: `CMP0212`, `RUNTIME_OUTPUT_DIRECTORY`, `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(CMP0212-common-custom.cmake)`.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file relies on the enclosing RunCMake case to determine whether configuration or build completed as expected.
