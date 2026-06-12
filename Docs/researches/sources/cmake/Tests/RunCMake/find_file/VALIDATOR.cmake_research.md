# Research: sources/cmake/Tests/RunCMake/find_file/VALIDATOR.cmake

## Purpose
This CMake script defines or exercises the `VALIDATOR` scenario in the `find_file` test area. It uses commands such as `function, message, endfunction, set, find_file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `CHECK_DEFAULT, CHECK_OK, CHECK_KO`. Primary CMake commands: `function, message, endfunction, set, find_file, unset`. Key variables referenced: `filename, result, CMAKE_CURRENT_SOURCE_DIR, FILE`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `function` and continues through `message, endfunction, set, find_file, unset` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `PrefixInPATH.h`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `function, message, endfunction, set, find_file, unset`. File snapshot: function(CHECK_DEFAULT result filename) message("CHECK='${filename}'") endfunction() function(CHECK_OK result filename)
