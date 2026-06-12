# Research: sources/cmake/Tests/RunCMake/find_library/VALIDATOR.cmake

## Purpose
This CMake script defines or exercises the `VALIDATOR` scenario in the `find_library` test area. It uses commands such as `list, function, message, endfunction, set` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `CHECK_DEFAULT, CHECK_OK, CHECK_KO`. Primary CMake commands: `list, function, message, endfunction, set, find_library, unset`. Key variables referenced: `filename, result, CMAKE_CURRENT_SOURCE_DIR, LIB`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `list` and continues through `function, message, endfunction, set, find_library` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `list, function, message, endfunction, set, find_library`. File snapshot: list(APPEND CMAKE_FIND_LIBRARY_PREFIXES lib) list(APPEND CMAKE_FIND_LIBRARY_SUFFIXES .a) function(CHECK_DEFAULT result filename) message("CHECK='${filename}'")
