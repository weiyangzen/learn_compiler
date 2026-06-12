# Research: sources/cmake/Tests/RunCMake/file/READ_SYMLINK-notsymlink.cmake

## Purpose
This CMake script defines or exercises the `READ_SYMLINK-notsymlink` scenario in the `file` test area. It uses commands such as `file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `file` entry point and any data it feeds into the surrounding harness.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `file`. File snapshot: file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/rel.sym" "") file(READ_SYMLINK "${CMAKE_CURRENT_BINARY_DIR}/rel.sym" result)
