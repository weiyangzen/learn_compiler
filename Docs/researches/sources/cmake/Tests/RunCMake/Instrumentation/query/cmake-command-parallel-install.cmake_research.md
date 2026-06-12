# Research: sources/cmake/Tests/RunCMake/Instrumentation/query/cmake-command-parallel-install.cmake

## Purpose
This CMake script encodes a focused `query` test case. It uses commands such as `set_property, cmake_instrumentation` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set_property, cmake_instrumentation`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set_property` and continues through `cmake_instrumentation` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `query` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set_property, cmake_instrumentation`. File snapshot: set_property(GLOBAL PROPERTY INSTALL_PARALLEL ON) cmake_instrumentation( API_VERSION 1
