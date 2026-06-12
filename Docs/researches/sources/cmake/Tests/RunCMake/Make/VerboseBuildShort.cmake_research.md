# Research: sources/cmake/Tests/RunCMake/Make/VerboseBuildShort.cmake

## Purpose
This CMake script encodes a focused `Make` test case. It uses commands such as `set, enable_language, string, add_executable, target_compile_definitions` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, enable_language, string, add_executable, target_compile_definitions`. Key variables referenced: `CMAKE_START_TEMP_FILE, CMAKE_C_COMPILE_OBJECT, CMAKE_END_TEMP_FILE`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `enable_language, string, add_executable, target_compile_definitions` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `hello.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Make` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, enable_language, string, add_executable, target_compile_definitions`. Companion artifacts mentioned in-file: `hello.c`. File snapshot: set(CMAKE_INTERMEDIATE_DIR_STRATEGY SHORT CACHE STRING "" FORCE) enable_language(C) # Make sure compile command is not hidden in a temp file.
