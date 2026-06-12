# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/repeat-until-fail-cmake.cmake

File profile: CMake script; 17 lines / 612 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `add_test()`, `set()`. Representative data values: `${CMAKE_CURRENT_BINARY_DIR}/test_output.txt`, `-DTEST_OUTPUT_FILE=${TEST_OUTPUT_FILE}`, `${CMAKE_CURRENT_SOURCE_DIR}/init.cmake`, `${CMAKE_CURRENT_SOURCE_DIR}/test1.cmake`, `initialization`, `hello.*hello`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CTestCommandLine` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CTestCommandLine` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `add_test()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
