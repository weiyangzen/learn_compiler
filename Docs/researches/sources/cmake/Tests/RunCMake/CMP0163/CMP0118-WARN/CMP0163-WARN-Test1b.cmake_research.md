# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-WARN/CMP0163-WARN-Test1b.cmake

## Purpose
This file is a thin CMP0163 wrapper case inside the `CMP0118-WARN` matrix. It derives the effective scenario from its own filename, preserves the CMP0118 context encoded by the directory, and includes the shared `CMP0163-Common-*` implementation.

## Important APIs/Data Structures
Key commands: `cmake_path`, `string`, `include`. Important variables/properties: `CMP0118`, `CMP0163`, `CMAKE_CURRENT_LIST_FILE`, `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(${CMAKE_CURRENT_LIST_DIR}/../${testcase}.cmake)`.

## Integration Points
The wrapper plugs into the CMP0163 matrix via `RunCMakeTest.cmake`, and its main job is to include the matching common test body with a policy mode inferred from the filename. Related sibling artifacts: `CMP0163-WARN-Test1b-result.txt`, `CMP0163-WARN-Test1b-stderr.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Filename-driven dispatch is fragile: changing the wrapper naming convention changes behavior without any explicit code error until the include path no longer resolves.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `CMP0163-WARN-Test1b-result.txt`, `CMP0163-WARN-Test1b-stderr.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
