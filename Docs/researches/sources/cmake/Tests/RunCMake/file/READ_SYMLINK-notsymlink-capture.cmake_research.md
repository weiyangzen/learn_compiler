# Research: sources/cmake/Tests/RunCMake/file/READ_SYMLINK-notsymlink-capture.cmake

## Purpose
This CMake script defines or exercises the `READ_SYMLINK-notsymlink-capture` scenario in the `file` test area. It uses commands such as `file, message, if, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file, message, if, endif`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, result, target`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `message, if, endif` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `file, message, if, endif`. File snapshot: file(READ_SYMLINK "${CMAKE_CURRENT_BINARY_DIR}/rel.sym" target RESULT result) message(STATUS "result: '${result}'") if(DEFINED target) message(FATAL_ERROR "Target variable should not be defined on failure, got:\n '${target}'")
