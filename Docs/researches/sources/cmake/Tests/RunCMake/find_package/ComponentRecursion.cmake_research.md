# Research: sources/cmake/Tests/RunCMake/find_package/ComponentRecursion.cmake

## Purpose
This CMake script defines or exercises the `ComponentRecursion` scenario in the `find_package` test area. It uses commands such as `set, find_package` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, find_package`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `find_package` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, find_package`. File snapshot: set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_LIST_DIR}) find_package(ComponentTest MODULE REQUIRED COMPONENTS A OPTIONAL_COMPONENTS B C)
