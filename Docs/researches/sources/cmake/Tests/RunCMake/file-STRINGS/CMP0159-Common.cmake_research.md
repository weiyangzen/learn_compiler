# Research: sources/cmake/Tests/RunCMake/file-STRINGS/CMP0159-Common.cmake

## Purpose
This CMake script defines or exercises the `CMP0159-Common` scenario in the `file-STRINGS` test area. It uses commands such as `function, message, endfunction, string, file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `output_results`. Primary CMake commands: `function, message, endfunction, string, file, output_results`. Key variables referenced: `msg, CMAKE_MATCH_0, CMAKE_MATCH_1, CMAKE_MATCH_2, CMAKE_MATCH_COUNT`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `function` and continues through `message, endfunction, string, file, output_results` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `CMP0159.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-STRINGS`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `function, message, endfunction, string, file, output_results`. File snapshot: function (output_results msg) message(STATUS "results from: ${msg}") message(STATUS "CMAKE_MATCH_0: -->${CMAKE_MATCH_0}<--") message(STATUS "CMAKE_MATCH_1: -->${CMAKE_MATCH_1}<--")
