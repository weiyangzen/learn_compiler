# Research: sources/cmake/Tests/RunCMake/find_package/ConfigureLog/cmake/FindWithInner.cmake

## Purpose
This CMake script defines or exercises the `FindWithInner` scenario in the `cmake` test area. It uses commands such as `find_package, set` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `find_package, set`. Key variables referenced: `CMAKE_FIND_PACKAGE_NAME, Inner_FOUND, Inner_VERSION`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `find_package` and continues through `set` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `cmake`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `find_package, set`. File snapshot: find_package(Inner) set("${CMAKE_FIND_PACKAGE_NAME}_FOUND" "${Inner_FOUND}") set("${CMAKE_FIND_PACKAGE_NAME}_VERSION" "${Inner_VERSION}")
