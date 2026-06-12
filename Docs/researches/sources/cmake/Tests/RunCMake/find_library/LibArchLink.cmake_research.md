# Research: sources/cmake/Tests/RunCMake/find_library/LibArchLink.cmake

## Purpose
This CMake script defines or exercises the `LibArchLink` scenario in the `find_library` test area. It uses commands such as `set, set_property, list, file, execute_process` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, set_property, list, file, execute_process, find_library, message`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CMAKE_COMMAND, TOP_LIBRARY, SUB_LIBRARY`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `set_property, list, file, execute_process, find_library` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, set_property, list, file, execute_process, find_library`. File snapshot: set(CMAKE_SIZEOF_VOID_P 4) set_property(GLOBAL PROPERTY FIND_LIBRARY_USE_LIB32_PATHS ON) list(APPEND CMAKE_FIND_LIBRARY_PREFIXES lib) list(APPEND CMAKE_FIND_LIBRARY_SUFFIXES .a)
