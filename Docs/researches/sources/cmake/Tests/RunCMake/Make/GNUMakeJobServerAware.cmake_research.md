# Research: sources/cmake/Tests/RunCMake/Make/GNUMakeJobServerAware.cmake

## Purpose
This CMake script encodes a focused `Make` test case. It uses commands such as `set, add_custom_command, add_custom_target` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, add_custom_command, add_custom_target`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `add_custom_command, add_custom_target` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Make` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, add_custom_command, add_custom_target`. File snapshot: set(CMAKE_INTERMEDIATE_DIR_STRATEGY FULL CACHE STRING "" FORCE) # Test JOB_SERVER_AWARE with custom commands add_custom_command(
