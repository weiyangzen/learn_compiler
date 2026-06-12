# Research: sources/cmake/Tests/RunCMake/find_package-CPS/ConfigMapped.cmake

## Purpose
This CMake script defines or exercises the `ConfigMapped` scenario in the `find_package-CPS` test area. It uses commands such as `include, find_package, set_target_properties, add_library, target_compile_definitions` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `include, find_package, set_target_properties, add_library, target_compile_definitions, target_link_libraries`. Key variables referenced: `CMAKE_BUILD_TYPE`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `find_package, set_target_properties, add_library, target_compile_definitions, target_link_libraries` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `Setup.cmake`. Referenced companion files: `Setup.cmake, config_test.c`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package-CPS`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `include, find_package, set_target_properties, add_library, target_compile_definitions, target_link_libraries`. File snapshot: include(Setup.cmake) # Verify that MAP_IMPORTED_CONFIG_${CMAKE_BUILD_TYPE} can be used to select a # configuration of a target imported via CPS find_package(ConfigMapped REQUIRED)
