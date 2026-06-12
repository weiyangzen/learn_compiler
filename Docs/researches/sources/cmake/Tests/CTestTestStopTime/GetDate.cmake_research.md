# Research: sources/cmake/Tests/CTestTestStopTime/GetDate.cmake

## Purpose
computes or formats time data for the stop-time fixture so the test can compare scheduling cutoffs against a known script result.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `macro()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `unset()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `endmacro()` is used directly in this file and drives the fixture behavior.
- `math()` is used directly in this file and drives the fixture behavior.
- `${GD_PREFIX}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${ARGV0}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Execution is linear and script-mode oriented: variables are prepared, checks run, and errors stop the test early.

## Dependencies
- References sibling or external path `)
  endif()

  # Retrieve the current date and time in the format:
  #
  # 01/12/2006  08:55:12
  # mm/dd/YYYY HH:MM:SS
  #
  unset(ENV{SOURCE_DATE_EPOCH})
  string(TIMESTAMP ` as an input artifact.
- The file sits beside related fixture inputs such as `CMakeLists.txt`, `CTestConfig.cmake`, `sleep.c`, `test.cmake.in`.

## Integration Points
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.

