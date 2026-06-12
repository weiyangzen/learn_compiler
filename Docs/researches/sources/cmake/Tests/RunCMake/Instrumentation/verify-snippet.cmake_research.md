# Research: sources/cmake/Tests/RunCMake/Instrumentation/verify-snippet.cmake

## Purpose
This CMake script defines reusable test logic around `snippet_has_fields, snippet_valid_timing, verify_snippet_data` and drives a targeted `Instrumentation` scenario through CMake commands such as `include_guard, include, function, get_filename_component`.

## Important APIs/Data Structures
Defined macros/functions: `snippet_has_fields, snippet_valid_timing, verify_snippet_data, verify_snippet_file`. Primary CMake commands: `include_guard, include, function, get_filename_component, json_has_key, if, else, json_missing_key`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, snippet, contents, dynamicSystemInfo, start, end, version, filename, result, role`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include_guard` and continues through `include, function, get_filename_component, json_has_key, if` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/json.cmake`. Referenced companion files: `/json.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases. Larger fixture or harness files are harder to review and can accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `include_guard, include, function, get_filename_component, json_has_key, if`. Companion artifacts mentioned in-file: `/json.cmake`. File snapshot: # Performs generic (non-project specific) validation of v1 Snippet File Contents include_guard() include(${CMAKE_CURRENT_LIST_DIR}/json.cmake)
