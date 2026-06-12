# Research: sources/cmake/Tests/RunCMake/find_package/ComponentRequiredAndOptional.cmake

## Purpose
This CMake script defines or exercises the `ComponentRequiredAndOptional` scenario in the `find_package` test area. It uses commands such as `find_package` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `find_package`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `find_package` entry point and any data it feeds into the surrounding harness.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `find_package`. File snapshot: find_package(NotHere REQUIRED CompA CompB CompC OPTIONAL_COMPONENTS CompA CompB CompD)
