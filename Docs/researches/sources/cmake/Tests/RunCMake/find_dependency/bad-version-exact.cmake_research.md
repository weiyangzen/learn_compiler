# Research: sources/cmake/Tests/RunCMake/find_dependency/bad-version-exact.cmake

## Purpose
This CMake script defines or exercises the `bad-version-exact` scenario in the `find_dependency` test area. It uses commands such as `set, include, find_dependency` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, include, find_dependency`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `include, find_dependency` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `CMakeFindDependencyMacro`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_dependency`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, include, find_dependency`. File snapshot: set(CMAKE_PREFIX_PATH "${CMAKE_CURRENT_SOURCE_DIR}") include(CMakeFindDependencyMacro) find_dependency(Pack1 1.1 EXACT REQUIRED)
