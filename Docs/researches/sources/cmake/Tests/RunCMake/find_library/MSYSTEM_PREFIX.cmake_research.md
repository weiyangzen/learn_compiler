# Research: sources/cmake/Tests/RunCMake/find_library/MSYSTEM_PREFIX.cmake

## Purpose
This CMake script defines or exercises the `MSYSTEM_PREFIX` scenario in the `find_library` test area. It uses commands such as `set, enable_language, find_library, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, enable_language, find_library, message`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, MSYSTEM_PREFIX_LIB`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `enable_language, find_library, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, enable_language, find_library, message`. File snapshot: set(ENV{MSYSTEM} "FAKEMSYS") set(ENV{MSYSTEM_PREFIX} "${CMAKE_CURRENT_LIST_DIR}/MSYSTEM_PREFIX") enable_language(C) find_library(MSYSTEM_PREFIX_LIB NAMES msystem_prefix)
