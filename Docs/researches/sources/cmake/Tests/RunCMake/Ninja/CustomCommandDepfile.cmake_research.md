# Research: sources/cmake/Tests/RunCMake/Ninja/CustomCommandDepfile.cmake

## Purpose
This CMake script encodes a focused `Ninja` test case. It uses commands such as `add_custom_command, add_custom_target, include` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_custom_command, add_custom_target, include`. Key variables referenced: `CMAKE_COMMAND, CMAKE_CURRENT_SOURCE_DIR, CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_custom_command` and continues through `add_custom_target, include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `CheckNoPrefixSubDir.cmake`. Referenced companion files: `hello.copy.c, /hello.c, hello.copy2.c, /hello.copy.c, /hello.copy2.c, CheckNoPrefixSubDir.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_custom_command, add_custom_target, include`. Companion artifacts mentioned in-file: `hello.copy.c, /hello.c, hello.copy2.c, /hello.copy.c, /hello.copy2.c, CheckNoPrefixSubDir.cmake`. File snapshot: add_custom_command( OUTPUT hello.copy.c COMMAND "${CMAKE_COMMAND}" -E copy
