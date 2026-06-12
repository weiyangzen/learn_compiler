# Research: sources/cmake/Tests/RunCMake/find_dependency/transitive/EConfig.cmake

## Purpose
This CMake script defines or exercises the `EConfig` scenario in the `transitive` test area. It uses commands such as `message, include, find_dependency` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `message, include, find_dependency`. Key variables referenced: `E_FIND_COMPONENTS, CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `message` and continues through `include, find_dependency` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `CMakeFindDependencyMacro`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `transitive`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `message, include, find_dependency`. File snapshot: message(STATUS "Loading E with components: '${E_FIND_COMPONENTS}'") include(CMakeFindDependencyMacro) find_dependency(A COMPONENTS A1 NO_DEFAULT_PATH PATHS ${CMAKE_CURRENT_LIST_DIR}) find_dependency(B COMPONENTS B1 NO_DEFAULT_PATH PATHS ${CMAKE_CURRENT_LIST_DIR})
