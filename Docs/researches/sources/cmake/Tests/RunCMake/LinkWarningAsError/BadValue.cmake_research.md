# Research: sources/cmake/Tests/RunCMake/LinkWarningAsError/BadValue.cmake

## Purpose
This CMake script encodes a focused `LinkWarningAsError` test case. It uses commands such as `enable_language, add_executable, set_property` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, add_executable, set_property`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `add_executable, set_property` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `main.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkWarningAsError` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, add_executable, set_property`. Companion artifacts mentioned in-file: `main.c`. File snapshot: enable_language(C) add_executable(main main.c) set_property(TARGET main PROPERTY LINK_WARNING_AS_ERROR FOO)
