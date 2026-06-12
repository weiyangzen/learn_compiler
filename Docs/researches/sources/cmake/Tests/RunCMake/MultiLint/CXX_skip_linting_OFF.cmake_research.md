# Research: sources/cmake/Tests/RunCMake/MultiLint/CXX_skip_linting_OFF.cmake

## Purpose
This CMake script encodes a focused `MultiLint` test case. It uses commands such as `enable_language, include, setup_skip_linter_test` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, include, setup_skip_linter_test`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `include, setup_skip_linter_test` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/setup_skip_linter_test.cmake`. Referenced companion files: `/setup_skip_linter_test.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MultiLint` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, include, setup_skip_linter_test`. Companion artifacts mentioned in-file: `/setup_skip_linter_test.cmake`. File snapshot: enable_language(CXX) include(${CMAKE_CURRENT_LIST_DIR}/setup_skip_linter_test.cmake) setup_skip_linter_test(CXX)
