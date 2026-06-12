# Research: sources/cmake/Tests/RunCMake/Instrumentation/check-generated-queries.cmake

## Purpose
This CMake script encodes a focused `Instrumentation` test case. It uses commands such as `include, foreach, set, json_equals, endforeach` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `include, foreach, set, json_equals, endforeach`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, RunCMake_TEST_BINARY_DIR, n, v1, expected_file, generated_file`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `foreach, set, json_equals, endforeach` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/json.cmake`. Referenced companion files: `/json.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, foreach, set, json_equals, endforeach`. Companion artifacts mentioned in-file: `/json.cmake`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/json.cmake) foreach(n IN LISTS generated_queries) set(expected_file "${RunCMake_TEST_BINARY_DIR}/query/query-${n}.json")
