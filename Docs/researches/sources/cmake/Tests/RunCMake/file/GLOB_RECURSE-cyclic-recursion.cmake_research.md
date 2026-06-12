# Research: sources/cmake/Tests/RunCMake/file/GLOB_RECURSE-cyclic-recursion.cmake

## Purpose
This CMake script defines or exercises the `GLOB_RECURSE-cyclic-recursion` scenario in the `file` test area. It uses commands such as `file, execute_process, list, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file, execute_process, list, message`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CMAKE_COMMAND, CONTENT_COUNT, CONTENT_LIST`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `execute_process, list, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `file, execute_process, list, message`. File snapshot: file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/test/depth1/depth2/depth3") execute_process(COMMAND ${CMAKE_COMMAND} -E create_symlink "${CMAKE_CURRENT_BINARY_DIR}/test" "${CMAKE_CURRENT_BINARY_DIR}/test/depth1/depth2/depth3/recursion") file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/test/abc" "message to write") execute_process(COMMAND ${CMAKE_COMMAND} -E create_symlink "${CMAKE_CURRENT_BINARY_DIR}/test/abc" "${CMAKE_CURRENT_BINARY_DIR}/test/depth1/depth2/depth3/file_symlink")
