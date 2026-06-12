# Research: sources/cmake/Tests/RunCMake/find_package/CMP0148-Interp-OLD.cmake

## Purpose
This CMake script defines or exercises the `CMP0148-Interp-OLD` scenario in the `find_package` test area. It uses commands such as `cmake_policy, set, find_package, if, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, set, find_package, if, message, endif`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `set, find_package, if, message, endif` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `FindPythonInterp.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, set, find_package, if, message, endif`. File snapshot: cmake_policy(SET CMP0148 OLD) set(_FindPythonInterp_testing TRUE) find_package(PythonInterp MODULE) if(NOT _FindPythonInterp_included)
