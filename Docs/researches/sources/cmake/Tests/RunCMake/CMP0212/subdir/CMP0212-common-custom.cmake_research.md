# Research: sources/cmake/Tests/RunCMake/CMP0212/subdir/CMP0212-common-custom.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0212`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `add_custom_command`, `add_custom_target`. Important variables/properties: `CMAKE_COMMAND`, `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
The script executes top to bottom without custom looping; the test behavior comes from the order of CMake commands and the policy state in effect while they run.

## Dependencies
This file depends on the surrounding RunCMake directory setup and default CMake built-in commands.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file relies on the enclosing RunCMake case to determine whether configuration or build completed as expected.
