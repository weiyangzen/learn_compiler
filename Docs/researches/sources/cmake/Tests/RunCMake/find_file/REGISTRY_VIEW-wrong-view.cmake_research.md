# Research: sources/cmake/Tests/RunCMake/find_file/REGISTRY_VIEW-wrong-view.cmake

## Purpose
This CMake script defines or exercises the `REGISTRY_VIEW-wrong-view` scenario in the `find_file` test area. It uses commands such as `find_file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `find_file`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `find_file` entry point and any data it feeds into the surrounding harness.

## Dependencies
Referenced companion files: `input.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `find_file`. File snapshot: find_file(result NAMES input.txt REGISTRY_VIEW WRONG_VIEW)
