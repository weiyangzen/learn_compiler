# Research: sources/cmake/Tests/RunCMake/Instrumentation/check-data-dir.cmake

## Purpose
This CMake script encodes a focused `Instrumentation` test case. It uses commands such as `include, file, if, add_error, endif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `include, file, if, add_error, endif, set, foreach, get_filename_component`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, v1, snippet, contents, role, target, result, outputs, testName, config`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `file, if, add_error, endif, set` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/verify-snippet.cmake, ${CMAKE_CURRENT_LIST_DIR}/json.cmake, ${CMAKE_CURRENT_LIST_DIR}/check-query-dir.cmake`. Referenced companion files: `/verify-snippet.cmake, /json.cmake, /check-query-dir.cmake, dummy.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases. Larger fixture or harness files are harder to review and can accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `include, file, if, add_error, endif, set`. Companion artifacts mentioned in-file: `/verify-snippet.cmake, /json.cmake, /check-query-dir.cmake, dummy.c`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/verify-snippet.cmake) include(${CMAKE_CURRENT_LIST_DIR}/json.cmake) include(${CMAKE_CURRENT_LIST_DIR}/check-query-dir.cmake)
