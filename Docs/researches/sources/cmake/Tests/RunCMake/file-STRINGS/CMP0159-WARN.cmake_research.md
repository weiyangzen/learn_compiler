# Research: sources/cmake/Tests/RunCMake/file-STRINGS/CMP0159-WARN.cmake

## Purpose
This CMake script defines or exercises the `CMP0159-WARN` scenario in the `file-STRINGS` test area. It uses commands such as `set, include` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, include`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `include` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `CMP0159-Common.cmake`. Referenced companion files: `CMP0159-Common.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-STRINGS`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, include`. File snapshot: set(CMAKE_POLICY_WARNING_CMP0159 TRUE) include(CMP0159-Common.cmake)
