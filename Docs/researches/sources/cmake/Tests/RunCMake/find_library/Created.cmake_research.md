# Research: sources/cmake/Tests/RunCMake/find_library/Created.cmake

## Purpose
This CMake script defines or exercises the `Created` scenario in the `find_library` test area. It uses commands such as `list, find_library, message, file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `list, find_library, message, file`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CREATED_LIBRARY`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `list` and continues through `find_library, message, file` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `list, find_library, message, file`. File snapshot: list(APPEND CMAKE_FIND_LIBRARY_PREFIXES lib) list(APPEND CMAKE_FIND_LIBRARY_SUFFIXES .a) find_library(CREATED_LIBRARY NAMES created
