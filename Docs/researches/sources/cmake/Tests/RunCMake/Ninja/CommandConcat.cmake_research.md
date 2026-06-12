# Research: sources/cmake/Tests/RunCMake/Ninja/CommandConcat.cmake

## Purpose
This CMake script encodes a focused `Ninja` test case. It uses commands such as `set, file, add_custom_target, add_dependencies` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, file, add_custom_target, add_dependencies`. Key variables referenced: `CMAKE_BINARY_DIR, output1, output2, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file, add_custom_target, add_dependencies` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/out1.txt, /out2.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, file, add_custom_target, add_dependencies`. Companion artifacts mentioned in-file: `/out1.txt, /out2.txt`. File snapshot: set(output1 ${CMAKE_BINARY_DIR}/out1.txt) set(output2 ${CMAKE_BINARY_DIR}/out2.txt) file(REMOVE ${output1} ${output2})
