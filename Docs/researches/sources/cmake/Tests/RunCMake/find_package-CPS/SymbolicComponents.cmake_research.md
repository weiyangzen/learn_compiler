# Research: sources/cmake/Tests/RunCMake/find_package-CPS/SymbolicComponents.cmake

## Purpose
This CMake script defines or exercises the `SymbolicComponents` scenario in the `find_package-CPS` test area. It uses commands such as `cmake_minimum_required, include, add_library, find_package, target_link_libraries` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `cmake_minimum_required, include, add_library, find_package, target_link_libraries`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `include, add_library, find_package, target_link_libraries` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `Setup.cmake`. Referenced companion files: `Setup.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package-CPS`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, include, add_library, find_package, target_link_libraries`. File snapshot: cmake_minimum_required(VERSION 4.0) include(Setup.cmake) add_library(bar INTERFACE) find_package(Symbolic REQUIRED COMPONENTS foo test)
