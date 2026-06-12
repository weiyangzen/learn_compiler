# Research: sources/cmake/Tests/RunCMake/IntermediateDirStrategy/Inspect.cmake

## Purpose
This CMake script encodes a focused `IntermediateDirStrategy` test case. It uses commands such as `enable_language, set, string, file` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, string, file`. Key variables referenced: `CMAKE_C_OUTPUT_EXTENSION, CMAKE_CURRENT_BINARY_DIR, info`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, string, file` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/info.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `IntermediateDirStrategy` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, string, file`. Companion artifacts mentioned in-file: `/info.cmake`. File snapshot: enable_language(C) set(info "") # Forward information about the C++ compile features.
