# Research: sources/cmake/Tests/RunCMake/find_package/ConfigureLog/cmake/FindParameterCheck.cmake

## Purpose
This CMake script defines or exercises the `FindParameterCheck` scenario in the `cmake` test area. It uses commands such as `set, if, elseif, else, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, if, elseif, else, endif`. Key variables referenced: `CMAKE_FIND_PACKAGE_NAME`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `if, elseif, else, endif` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `cmake`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, if, elseif, else, endif`. File snapshot: set("${CMAKE_FIND_PACKAGE_NAME}_VERSION" "1.2") if (${CMAKE_FIND_PACKAGE_NAME}_FIND_VERSION_EXACT AND NOT ${CMAKE_FIND_PACKAGE_NAME}_VERSION VERSION_EQUAL ${CMAKE_FIND_PACKAGE_NAME}_FIND_VERSION) set("${CMAKE_FIND_PACKAGE_NAME}_FOUND" 0)
