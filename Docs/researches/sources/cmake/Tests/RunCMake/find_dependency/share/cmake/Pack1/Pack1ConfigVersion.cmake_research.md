# Research: sources/cmake/Tests/RunCMake/find_dependency/share/cmake/Pack1/Pack1ConfigVersion.cmake

## Purpose
This CMake script defines or exercises the `Pack1ConfigVersion` scenario in the `Pack1` test area. It uses commands such as `set, if, else, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, if, else, endif`. Key variables referenced: `PACKAGE_VERSION, PACKAGE_FIND_VERSION`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `if, else, endif` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `Pack1`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `set, if, else, endif`. File snapshot: set(PACKAGE_VERSION "1.3") if("${PACKAGE_VERSION}" VERSION_LESS "${PACKAGE_FIND_VERSION}" ) set(PACKAGE_VERSION_COMPATIBLE FALSE) else()
