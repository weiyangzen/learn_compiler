# Research: sources/cmake/Tests/RunCMake/Instrumentation/json.cmake

## Purpose
This CMake script defines reusable test logic around `read_json, add_error, json_error` and drives a targeted `Instrumentation` scenario through CMake commands such as `include_guard, function, file, return`.

## Important APIs/Data Structures
Defined macros/functions: `read_json, add_error, json_error, json_has_key, json_missing_key, json_assert_key, json_equals`. Primary CMake commands: `include_guard, function, file, return, endfunction, string, add_error, cmake_parse_arguments`. Key variables referenced: `filename, outvar, error, file, ARGN, key, json, data, expected, expected_file`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include_guard` and continues through `function, file, return, endfunction, string` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include_guard, function, file, return, endfunction, string`. File snapshot: include_guard() # Read the JSON `filename` into `outvar`. function(read_json filename outvar)
