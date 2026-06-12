# Research: sources/cmake/Tests/RunCMake/file/GLOB-CONFIGURE_DEPENDS-CMP0009-RerunCMake.cmake

## Purpose
This CMake script defines or exercises the `GLOB-CONFIGURE_DEPENDS-CMP0009-RerunCMake` scenario in the `file` test area. It uses commands such as `message, file, add_custom_target` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `message, file, add_custom_target`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CMAKE_COMMAND, CONTENT_LIST`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `message` and continues through `file, add_custom_target` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `message, file, add_custom_target`. File snapshot: message(STATUS "Running CMake on GLOB-CONFIGURE_DEPENDS-CMP0009-RerunCMake") file(GLOB_RECURSE CONTENT_LIST CONFIGURE_DEPENDS
