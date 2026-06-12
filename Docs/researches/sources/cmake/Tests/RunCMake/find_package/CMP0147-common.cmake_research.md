# Research: sources/cmake/Tests/RunCMake/find_package/CMP0147-common.cmake

## Purpose
This CMake script defines or exercises the `CMP0147-common` scenario in the `find_package` test area. It uses commands such as `cmake_policy, set, find_package` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, set, find_package`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `set, find_package` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, set, find_package`. File snapshot: cmake_policy(SET CMP0146 OLD) set(_FindCUDA_testing TRUE) find_package(CUDA MODULE)
