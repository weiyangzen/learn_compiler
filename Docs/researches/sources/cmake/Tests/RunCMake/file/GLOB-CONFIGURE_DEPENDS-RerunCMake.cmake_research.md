# Research: sources/cmake/Tests/RunCMake/file/GLOB-CONFIGURE_DEPENDS-RerunCMake.cmake

## Purpose
This CMake script defines or exercises the `GLOB-CONFIGURE_DEPENDS-RerunCMake` scenario in the `file` test area. It uses commands such as `message, file, string, add_custom_target, if` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `message, file, string, add_custom_target, if, endif`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CONTENT_LIST, CMAKE_COMMAND, CONTENT_LIST_HASH`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `message` and continues through `file, string, add_custom_target, if, endif` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `message, file, string, add_custom_target, if, endif`. File snapshot: message(STATUS "Running CMake on GLOB-CONFIGURE_DEPENDS-RerunCMake") file(GLOB_RECURSE CONTENT_LIST CONFIGURE_DEPENDS
