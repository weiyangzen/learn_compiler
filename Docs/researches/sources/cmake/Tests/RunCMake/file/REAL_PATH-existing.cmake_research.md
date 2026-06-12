# Research: sources/cmake/Tests/RunCMake/file/REAL_PATH-existing.cmake

## Purpose
This CMake script defines or exercises the `REAL_PATH-existing` scenario in the `file` test area. It uses commands such as `file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `file` entry point and any data it feeds into the surrounding harness.

## Dependencies
Referenced companion files: `dir/empty.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `file`. File snapshot: file(REAL_PATH "dir" real_path_dir) file(REAL_PATH "dir/empty.txt" real_path_file)
