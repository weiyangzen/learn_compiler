# Research: sources/cmake/Tests/RunCMake/file/INSTALL-SYMLINK.cmake

## Purpose
This CMake script defines or exercises the `INSTALL-SYMLINK` scenario in the `file` test area. It uses commands such as `set, file, execute_process, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, file, execute_process, message`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, src, dst, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file, execute_process, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, file, execute_process, message`. File snapshot: set(src "${CMAKE_CURRENT_BINARY_DIR}/src") set(dst "${CMAKE_CURRENT_BINARY_DIR}/dst") file(REMOVE RECURSE "${src}") file(REMOVE RECURSE "${dst}")
