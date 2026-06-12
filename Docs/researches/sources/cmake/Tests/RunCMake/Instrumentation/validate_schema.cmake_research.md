# Research: sources/cmake/Tests/RunCMake/Instrumentation/validate_schema.cmake

## Purpose
This CMake script defines reusable test logic around `validate_schema` and drives a targeted `Instrumentation` scenario through CMake commands such as `function, if, execute_process, string`.

## Important APIs/Data Structures
Defined macros/functions: `validate_schema`. Primary CMake commands: `function, if, execute_process, string, endif, return, endfunction`. Key variables referenced: `Python_EXECUTABLE, CMAKE_CURRENT_LIST_DIR, json_file, schema_file, expected_result, output, result`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `function` and continues through `if, execute_process, string, endif, return` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `function, if, execute_process, string, endif, return`. File snapshot: function(validate_schema json_file schema_file expected_result) if (Python_EXECUTABLE AND CMake_TEST_JSON_SCHEMA) execute_process(
