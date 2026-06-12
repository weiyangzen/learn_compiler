# Research: sources/cmake/Tests/RunCMake/file/LOCK-lowercase.cmake

## Purpose
This CMake script defines or exercises the `LOCK-lowercase` scenario in the `file` test area. It uses commands such as `set, if, string, endif, file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, if, string, endif, file`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, lock`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `if, string, endif, file` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `set, if, string, endif, file`. File snapshot: set(lock "${CMAKE_CURRENT_BINARY_DIR}/file-to-lock") if(WIN32) string(TOLOWER ${lock} lock) endif()
