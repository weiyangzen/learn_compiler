# Research: sources/cmake/Tests/RunCMake/find_library/IgnoreStagingAndInstallPrefix.cmake

## Purpose
This CMake script defines or exercises the `IgnoreStagingAndInstallPrefix` scenario in the `find_library` test area. It uses commands such as `include` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `include`.

## Control Flow
Execution is declarative and top-to-bottom. The file's behavior is dominated by a single `include` entry point and any data it feeds into the surrounding harness.

## Dependencies
Included CMake modules: `IgnoreInstallPrefix.cmake`. Referenced companion files: `IgnoreInstallPrefix.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `include`. File snapshot: include(IgnoreInstallPrefix.cmake)
