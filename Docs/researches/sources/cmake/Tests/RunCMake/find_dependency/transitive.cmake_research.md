# Research: sources/cmake/Tests/RunCMake/find_dependency/transitive.cmake

## Purpose
This CMake script defines or exercises the `transitive` scenario in the `find_dependency` test area. It uses commands such as `message, find_package` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `message, find_package`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `message` and continues through `find_package` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_dependency`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `message, find_package`. File snapshot: message(STATUS "begin") find_package(E REQUIRED NO_DEFAULT_PATH PATHS ${CMAKE_CURRENT_SOURCE_DIR}/transitive) message(STATUS "end")
