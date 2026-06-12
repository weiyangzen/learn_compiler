# Research: sources/cmake/Tests/RunCMake/Instrumentation/verify-trace.cmake

## Purpose
This CMake script defines reusable test logic around `trace_entry_has_fields, trace_valid_entry, verify_trace_entry` and drives a targeted `Instrumentation` scenario through CMake commands such as `include, function, json_has_key, return`.

## Important APIs/Data Structures
Defined macros/functions: `trace_entry_has_fields, trace_valid_entry, verify_trace_entry, verify_trace_file_name`. Primary CMake commands: `include, function, json_has_key, return, endfunction, string, if, json_error`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, trace, entry, ph, start, duration, pid, tid, args, cat`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `function, json_has_key, return, endfunction, string` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/json.cmake, ${CMAKE_CURRENT_LIST_DIR}/verify-snippet.cmake`. Referenced companion files: `/json.cmake, /verify-snippet.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, function, json_has_key, return, endfunction, string`. Companion artifacts mentioned in-file: `/json.cmake, /verify-snippet.cmake`. File snapshot: # Performs generic (non-project specific) validation of Trace File Contents include(${CMAKE_CURRENT_LIST_DIR}/json.cmake) include(${CMAKE_CURRENT_LIST_DIR}/verify-snippet.cmake)
