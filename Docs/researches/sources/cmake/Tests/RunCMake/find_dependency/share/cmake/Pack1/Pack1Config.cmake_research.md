# Research: sources/cmake/Tests/RunCMake/find_dependency/share/cmake/Pack1/Pack1Config.cmake

## Purpose
This CMake script defines or exercises the `Pack1Config` scenario in the `Pack1` test area. It uses commands such as `add_library` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `add_library`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `add_library` entry point and any data it feeds into the surrounding harness.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `Pack1`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `add_library`. File snapshot: add_library(Pack1::Lib INTERFACE IMPORTED)
