# Research: sources/cmake/Tests/RunCMake/Instrumentation/query/cmake-command.cmake

## Purpose
This CMake script encodes a focused `query` test case. It uses commands such as `cmake_instrumentation` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_instrumentation`. Key variables referenced: `CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_instrumentation` and continues through `` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `query` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_instrumentation`. File snapshot: # Query 0 cmake_instrumentation( API_VERSION 1
