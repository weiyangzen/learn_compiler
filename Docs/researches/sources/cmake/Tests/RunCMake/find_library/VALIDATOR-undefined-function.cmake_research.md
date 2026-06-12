# Research: sources/cmake/Tests/RunCMake/find_library/VALIDATOR-undefined-function.cmake

## Purpose
This CMake script defines or exercises the `VALIDATOR-undefined-function` scenario in the `find_library` test area. It uses commands such as `find_library` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `find_library`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `find_library` entry point and any data it feeds into the surrounding harness.

## Dependencies
Referenced companion files: `input.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `find_library`. File snapshot: find_library(result NAMES input.txt VALIDATOR undefined)
