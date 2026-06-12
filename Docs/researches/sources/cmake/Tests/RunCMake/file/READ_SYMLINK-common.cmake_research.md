# Research: sources/cmake/Tests/RunCMake/file/READ_SYMLINK-common.cmake

## Purpose
This CMake script defines or exercises the `READ_SYMLINK-common` scenario in the `file` test area. It uses commands such as `file, if, string, endif, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file, if, string, endif, message`. Key variables referenced: `link, target, result`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `if, string, endif, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `file, if, string, endif, message`. File snapshot: file(READ_SYMLINK "${link}" target RESULT result) if(CMAKE_HOST_WIN32) string(REPLACE [[\]] [[/]] target "${target}") endif()
