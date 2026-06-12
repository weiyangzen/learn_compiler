# Research: sources/cmake/Tests/RunCMake/find_package/CMP0144-WARN-CaseSensitive-Mixed.cmake

## Purpose
This CMake script defines or exercises the `CMP0144-WARN-CaseSensitive-Mixed` scenario in the `find_package` test area. It uses commands such as `cmake_policy, include` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, include`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `include` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `CMP0144-common.cmake`. Referenced companion files: `CMP0144-common.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, include`. File snapshot: cmake_policy(VERSION 3.26) # (do not set CMP0144) include(CMP0144-common.cmake)
