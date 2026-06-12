# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-WARN/CMP0163-WARN-Test2a.cmake

## Purpose
This file is a thin CMP0163 wrapper case inside the `CMP0118-WARN` matrix. It derives the effective scenario from its own filename, preserves the CMP0118 context encoded by the directory, and includes the shared `CMP0163-Common-*` implementation.

## Important APIs/Data Structures
Key commands: `cmake_path`, `include`. Important variables/properties: `CMAKE_CURRENT_LIST_FILE`, `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(${CMAKE_CURRENT_LIST_DIR}/../${test_file})`.

## Integration Points
The wrapper plugs into the CMP0163 matrix via `RunCMakeTest.cmake`, and its main job is to include the matching common test body with a policy mode inferred from the filename.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file relies on the enclosing RunCMake case to determine whether configuration or build completed as expected.
