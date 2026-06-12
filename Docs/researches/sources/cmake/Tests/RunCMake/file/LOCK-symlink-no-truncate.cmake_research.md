# Research: sources/cmake/Tests/RunCMake/file/LOCK-symlink-no-truncate.cmake

## Purpose
This CMake script defines or exercises the `LOCK-symlink-no-truncate` scenario in the `file` test area. It uses commands such as `set, file, message, if, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, file, message, if, endif`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, target_file, original_content, lock_symlink, lock_result, final_content`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file, message, if, endif` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/target_file.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `set, file, message, if, endif`. File snapshot: # Test that file(LOCK) does not truncate existing files when the lock path # is a symlink pointing to another file. This is a regression test for a # data destruction vulnerability (CWE-59). set(target_file "${CMAKE_CURRENT_BINARY_DIR}/target_file.txt")
