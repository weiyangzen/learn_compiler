# Research: sources/cmake/Tests/RunCMake/find_dependency/share/cmake/Pack2/Pack2Config.cmake

## Purpose
This CMake script defines or exercises the `Pack2Config` scenario in the `Pack2` test area. It uses commands such as `include, find_dependency, add_library, set_target_properties` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `include, find_dependency, add_library, set_target_properties`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `find_dependency, add_library, set_target_properties` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `CMakeFindDependencyMacro`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `Pack2`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `include, find_dependency, add_library, set_target_properties`. File snapshot: include(CMakeFindDependencyMacro) find_dependency(Pack1 PATHS ${CMAKE_CURRENT_LIST_DIR}/..) add_library(Pack2::Lib INTERFACE IMPORTED) set_target_properties(Pack2::Lib PROPERTIES INTERFACE_LINK_LIBRARIES Pack1::Lib)
