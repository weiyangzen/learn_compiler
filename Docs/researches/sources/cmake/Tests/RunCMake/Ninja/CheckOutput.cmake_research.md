# Research: sources/cmake/Tests/RunCMake/Ninja/CheckOutput.cmake

## Purpose
This CMake script encodes a focused `Ninja` test case. It uses commands such as `set, add_custom_command, if, endif, file` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, add_custom_command, if, endif, file, add_custom_target`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, hello_output, hello_output_ref, HELLO_OUTPUT_STRING, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `add_custom_command, if, endif, file, add_custom_target` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `set, add_custom_command, if, endif, file, add_custom_target`. File snapshot: # Add rules to check the generated executable works. set(hello_output "${CMAKE_CURRENT_BINARY_DIR}/hello.output") add_custom_command(
