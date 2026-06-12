# Research: sources/cmake/Tests/RunCMake/find_library/NO_CACHE.cmake

## Purpose
This CMake script defines or exercises the `NO_CACHE` scenario in the `find_library` test area. It uses commands such as `list, find_library, if, message, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `list, find_library, if, message, endif, cmake_policy, file, set, unset, set_property`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR, LIB_exists, LIB_doNotExists, CMAKE_BINARY_DIR, LIB_cache`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `list` and continues through `find_library, if, message, endif, cmake_policy` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `list, find_library, if, message, endif, cmake_policy`. File snapshot: list(APPEND CMAKE_FIND_LIBRARY_PREFIXES lib) list(APPEND CMAKE_FIND_LIBRARY_SUFFIXES .a) find_library(LIB_exists NAMES PrefixInPATH
