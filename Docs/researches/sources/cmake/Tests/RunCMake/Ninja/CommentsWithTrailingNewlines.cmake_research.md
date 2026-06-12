# Research: sources/cmake/Tests/RunCMake/Ninja/CommentsWithTrailingNewlines.cmake

## Purpose
This CMake script encodes a focused `Ninja` test case. It uses commands such as `enable_language, add_executable, add_custom_command` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, add_executable, add_custom_command`. Key variables referenced: `CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `add_executable, add_custom_command` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `hello.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, add_executable, add_custom_command`. Companion artifacts mentioned in-file: `hello.c`. File snapshot: enable_language(C) add_executable(comments_with_newlines hello.c) add_custom_command(TARGET comments_with_newlines PRE_LINK
