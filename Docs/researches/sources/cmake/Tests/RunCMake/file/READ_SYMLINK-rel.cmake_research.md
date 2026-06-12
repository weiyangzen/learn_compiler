# Research: sources/cmake/Tests/RunCMake/file/READ_SYMLINK-rel.cmake

## Purpose
This CMake script defines or exercises the `READ_SYMLINK-rel` scenario in the `file` test area. It uses commands such as `include` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `include`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `include` entry point and any data it feeds into the surrounding harness.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/READ_SYMLINK-common.cmake`. Referenced companion files: `/READ_SYMLINK-common.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `include`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/READ_SYMLINK-common.cmake)
