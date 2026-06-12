# Research: sources/cmake/Tests/RunCMake/CTestResourceAllocation/dynamic-resource-multiple-setup-fixtures.cmake

File profile: CMake script; 10 lines / 475 characters.
Suite context: `CTestResourceAllocation`. RunCMake coverage for static and dynamic test resource allocation, fixture ordering, and spec validation.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `add_test()`. Representative data values: `${CMAKE_COMMAND}`, `${CTEST_DYNAMIC_RESOURCE_SPEC_FILE}`, `${CMAKE_BINARY_DIR}`, `${CMAKE_BINARY_DIR}/dynamic-resspec.json`, `ResourceSpec;InvalidResourceSpec`, `ResourceSpec`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CTestResourceAllocation` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CTestResourceAllocation` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
Resource-allocation tests are timing- and environment-sensitive because they coordinate files, locks, and parallel scheduling.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `add_test()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
