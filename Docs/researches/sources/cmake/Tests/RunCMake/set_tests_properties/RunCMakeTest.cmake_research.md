# Research: sources/cmake/Tests/RunCMake/set_tests_properties/RunCMakeTest.cmake

## Purpose
Harness for `set_tests_properties(... DIRECTORY ...)` behavior and invalid directory diagnostics.

## Important APIs/Data Structures
Uses `run_cmake(...)`, sets `RunCMake_TEST_BINARY_DIR`, and then calls `run_cmake_command(...)` with `${CMAKE_CTEST_COMMAND}` to exercise the configured tests.

## Control Flow
The file first runs the invalid-directory diagnostic scenario, then configures the valid DIRECTORY case in a named binary tree and executes CTest against that tree.

## Dependencies
Depends on the shared RunCMake helpers, sibling scenario scripts, and `ctest` availability.

## Integration Points
Connects directory-scoped test-property configuration to a real test execution pass in the RunCMake framework.

## Risks
Incorrect reuse of `RunCMake_TEST_BINARY_DIR` would cause the configure and test steps to diverge, weakening the coverage.

## Test/Build Signals
End-to-end signal because success depends on both configuration and subsequent CTest discovery/execution.
