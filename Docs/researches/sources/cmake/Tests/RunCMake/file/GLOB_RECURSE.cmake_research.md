# Research: sources/cmake/Tests/RunCMake/file/GLOB_RECURSE.cmake

## Purpose
This CMake script defines or exercises the `GLOB_RECURSE` scenario in the `file` test area. It uses commands such as `file, list, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file, list, message`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CONTENT_COUNT, CONTENT_LIST`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `list, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `file, list, message`. File snapshot: file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/test/dir 1/empty_dir") file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/test/dir 1/non_empty_dir") file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/test/dir 2/empty_dir") file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/test/dir 2/non_empty_dir")
