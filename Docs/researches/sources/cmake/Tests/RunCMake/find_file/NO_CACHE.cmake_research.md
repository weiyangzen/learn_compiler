# Research: sources/cmake/Tests/RunCMake/find_file/NO_CACHE.cmake

## Purpose
This CMake script defines or exercises the `NO_CACHE` scenario in the `find_file` test area. It uses commands such as `find_file, if, message, endif, cmake_policy` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `find_file, if, message, endif, cmake_policy, file, set, unset, set_property`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR, FILE_exists, FILE_doNotExists, CMAKE_BINARY_DIR, FILE_cache`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `find_file` and continues through `if, message, endif, cmake_policy, file` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `PrefixInPATH.h, doNotExists.h, /PrefixInPATH.h, /include/PrefixInPATH.h`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `find_file, if, message, endif, cmake_policy, file`. File snapshot: find_file(FILE_exists NAMES PrefixInPATH.h PATHS ${CMAKE_CURRENT_SOURCE_DIR}/include NO_CACHE
