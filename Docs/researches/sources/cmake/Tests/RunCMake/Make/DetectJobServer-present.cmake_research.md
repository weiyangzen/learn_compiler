# Research: sources/cmake/Tests/RunCMake/Make/DetectJobServer-present.cmake

## Purpose
This CMake script encodes a focused `Make` test case. It uses commands such as `add_custom_command, add_custom_target` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_custom_command, add_custom_target`. Key variables referenced: `DETECT_JOBSERVER, CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_custom_command` and continues through `add_custom_target` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `custom_command.txt, /custom_command.txt, custom_target.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Make` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_custom_command, add_custom_target`. Companion artifacts mentioned in-file: `custom_command.txt, /custom_command.txt, custom_target.txt`. File snapshot: # Verifies that the jobserver is present add_custom_command(OUTPUT custom_command.txt JOB_SERVER_AWARE ON
