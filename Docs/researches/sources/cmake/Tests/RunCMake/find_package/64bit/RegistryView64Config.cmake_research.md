# Research: sources/cmake/Tests/RunCMake/find_package/64bit/RegistryView64Config.cmake

## Purpose
This CMake script defines or exercises the `RegistryView64Config` scenario in the `64bit` test area. It uses commands such as `if, message, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `if, message, endif`. Key variables referenced: `EXPECTED_LOCATION`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `message, endif` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `64bit`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `if, message, endif`. File snapshot: if (NOT EXPECTED_LOCATION STREQUAL "64bit") message (SEND_ERROR "RegistryViewConfig: location is '64bit' but expects '${EXPECTED_LOCATION}'") endif()
