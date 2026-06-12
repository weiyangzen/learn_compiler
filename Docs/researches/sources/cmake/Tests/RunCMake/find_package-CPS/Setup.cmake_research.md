# Research: sources/cmake/Tests/RunCMake/find_package-CPS/Setup.cmake

## Purpose
This CMake script defines or exercises the `Setup` scenario in the `find_package-CPS` test area. It uses commands such as `enable_language, set` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package-CPS`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set`. File snapshot: enable_language(CXX) # Protect tests from running inside the default install prefix. set(CMAKE_INSTALL_PREFIX "${CMAKE_CURRENT_BINARY_DIR}/NotDefaultPrefix") # Disable built-in search paths.
