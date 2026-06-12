# Research: sources/cmake/Tests/RunCMake/find_package-CPS/License.cmake

## Purpose
This CMake script defines or exercises the `License` scenario in the `find_package-CPS` test area. It uses commands such as `cmake_minimum_required, include, set, find_package, function` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `expect_license`. Primary CMake commands: `cmake_minimum_required, include, set, find_package, function, if, get_target_property, message, endif, else`. Key variables referenced: `COMPONENT, license, EXPECTED`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `include, set, find_package, function, if` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `Setup.cmake`. Referenced companion files: `Setup.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package-CPS`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, include, set, find_package, function, if`. File snapshot: cmake_minimum_required(VERSION 4.0) include(Setup.cmake) set(CMAKE_FIND_PACKAGE_SORT_ORDER NAME) set(CMAKE_FIND_PACKAGE_SORT_DIRECTION DEC)
