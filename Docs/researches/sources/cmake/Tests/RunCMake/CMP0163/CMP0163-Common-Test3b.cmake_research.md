# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0163-Common-Test3b.cmake

## Purpose
This file is a shared CMP0163 scenario body. Per-policy wrapper scripts include it so the same source-property experiment can be executed under different combinations of CMP0163 and CMP0118 behavior.

## Important APIs/Data Structures
Key commands: `include`, `set_property`, `get_and_print_GENERATED_property`, `add_custom_target`, `target_sources`. Important variables/properties: `CMAKE_CURRENT_LIST_DIR`, `CMP0163`, `CMAKE_CURRENT_BINARY_DIR`, `GENERATED`, `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(${CMAKE_CURRENT_LIST_DIR}/CMP0163-Common-Helper.cmake)`.

## Integration Points
The file is included by wrapper cases such as `CMP0163-OLD-Test3b.cmake`, `CMP0163-WARN-Test3b.cmake`, which lets one implementation be exercised under different policy settings.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file relies on the enclosing RunCMake case to determine whether configuration or build completed as expected.
