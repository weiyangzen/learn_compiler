# Research: sources/cmake/Tests/RunCMake/Instrumentation/hook.cmake

## Purpose
This CMake script defines reusable test logic around `check_args, init_query_var, add_error` and drives a targeted `Instrumentation` scenario through CMake commands such as `cmake_minimum_required, include, math, set`.

## Important APIs/Data Structures
Defined macros/functions: `check_args, init_query_var, add_error`. Primary CMake commands: `cmake_minimum_required, include, math, set, if, message, endif, function`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, CMAKE_ARGC, last_arg_idx, index, var, output_var, input_var, contents, hook, error`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `include, math, set, if, message` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/json.cmake, ${CMAKE_CURRENT_LIST_DIR}/validate_schema.cmake, ${CMAKE_CURRENT_LIST_DIR}/verify-snippet.cmake, ${CMAKE_CURRENT_LIST_DIR}/verify-trace.cmake`. Referenced companion files: `/json.cmake, /validate_schema.cmake, /verify-snippet.cmake, /verify-trace.cmake, hook.cmake, -stdout.txt, /../../../Help/manual/instrumentation/index-v1-schema.json, RunCMake.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases. Larger fixture or harness files are harder to review and can accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, include, math, set, if, message`. Companion artifacts mentioned in-file: `/json.cmake, /validate_schema.cmake, /verify-snippet.cmake, /verify-trace.cmake, hook.cmake, -stdout.txt`. File snapshot: cmake_minimum_required(VERSION 3.30) include(${CMAKE_CURRENT_LIST_DIR}/json.cmake) include(${CMAKE_CURRENT_LIST_DIR}/validate_schema.cmake)
