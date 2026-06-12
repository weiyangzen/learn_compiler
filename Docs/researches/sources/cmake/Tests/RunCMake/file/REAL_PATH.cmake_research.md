# Research: sources/cmake/Tests/RunCMake/file/REAL_PATH.cmake

## Purpose
This CMake script defines or exercises the `REAL_PATH` scenario in the `file` test area. It uses commands such as `if, file, message, endif, cmake_policy` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `if, file, message, endif, cmake_policy, If, cmake_path, else, set, string`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, real_binary_dir, real_path, HOME_DIR, in, low, out`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `file, message, endif, cmake_policy, If` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/test.txt, test.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `if, file, message, endif, cmake_policy, If`. File snapshot: if (NOT WIN32 OR CYGWIN) file(REAL_PATH "${CMAKE_CURRENT_BINARY_DIR}" real_binary_dir) file(TOUCH "${CMAKE_CURRENT_BINARY_DIR}/test.txt") file(REMOVE "${CMAKE_CURRENT_BINARY_DIR}/test.sym")
