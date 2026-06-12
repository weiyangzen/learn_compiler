# Research: sources/cmake/Tests/RunCMake/Instrumentation/check-query-dir.cmake

## Purpose
This CMake script encodes a focused `Instrumentation` test case. It uses commands such as `include, file, foreach, validate_schema, endforeach` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `include, file, foreach, validate_schema, endforeach`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, v1, queries, query, schema_validate_result`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `file, foreach, validate_schema, endforeach` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/verify-snippet.cmake, ${CMAKE_CURRENT_LIST_DIR}/json.cmake, ${CMAKE_CURRENT_LIST_DIR}/validate_schema.cmake`. Referenced companion files: `/verify-snippet.cmake, /json.cmake, /validate_schema.cmake, /../../../Help/manual/instrumentation/query-v1-schema.json`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, file, foreach, validate_schema, endforeach`. Companion artifacts mentioned in-file: `/verify-snippet.cmake, /json.cmake, /validate_schema.cmake, /../../../Help/manual/instrumentation/query-v1-schema.json`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/verify-snippet.cmake) include(${CMAKE_CURRENT_LIST_DIR}/json.cmake) include(${CMAKE_CURRENT_LIST_DIR}/validate_schema.cmake)
