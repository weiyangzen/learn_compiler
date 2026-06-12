# Research: sources/cmake/Tests/RunCMake/Make/MakefileConflict.cmake

## Purpose
This CMake script encodes a focused `Make` test case. It uses commands such as `add_custom_target, file` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_custom_target, file`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_custom_target` and continues through `file` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Make` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_custom_target, file`. File snapshot: add_custom_target(Custom) # Write a file that GNU make will prefer over "Makefile" # if 'cmake --build' does not explicitly specify it.
