# Research: sources/cmake/Tests/RunCMake/test_include_dirs/RunCMakeTest.cmake

## Purpose
Harness for `TEST_INCLUDE_FILES` / test include directory behavior using a real CTest invocation.

## Important APIs/Data Structures
Unsets `CTEST_PARALLEL_LEVEL` and `CTEST_OUTPUT_ON_FAILURE`, then uses `run_cmake(...)` and `run_cmake_command(...)` to configure, build, and run CTest in one preserved binary tree.

## Control Flow
The helper `run_TID()` creates a clean binary directory, configures the `TID` scenario, builds it in Debug, and runs `ctest` so stdout can be matched against the fixture.

## Dependencies
Depends on `RunCMake`, `ctest`, sibling scenario files, and the `TID-test-stdout.txt` oracle.

## Integration Points
Bridges CMake test registration behavior to an end-to-end build plus `ctest` execution.

## Risks
Because the suite executes `ctest`, any environment leakage or platform-specific test naming differences can invalidate the regex fixture.

## Test/Build Signals
Strong end-to-end signal: it validates configured tests by actually building and running them.
