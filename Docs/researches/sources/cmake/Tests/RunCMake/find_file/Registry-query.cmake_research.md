# Research: sources/cmake/Tests/RunCMake/find_file/Registry-query.cmake

## Purpose
This CMake script defines or exercises the `Registry-query` scenario in the `find_file` test area. It uses commands such as `function, cmake_language, message, endif, endfunction` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `CHECK`. Primary CMake commands: `function, cmake_language, message, endif, endfunction, cmake_policy, set, unset, find_file, check`. Key variables referenced: `expression, query, result, CMAKE_CURRENT_SOURCE_DIR, FILE_DIR, ARCH, FILE_DIR2, result2`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `function` and continues through `cmake_language, message, endif, endfunction, cmake_policy` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `file.txt, /file.txt, default.64bit/file.txt, default.32bit/file.txt, file32bit.txt, default.32bit/file32bit.txt, file64bit.txt, default.64bit/file64bit.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed. Larger fixtures and logs are harder to audit and may accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `function, cmake_language, message, endif, endfunction, cmake_policy`. File snapshot: # helper function for test validation function(CHECK query result expression) cmake_language(EVAL CODE "if (NOT (${expression}))
