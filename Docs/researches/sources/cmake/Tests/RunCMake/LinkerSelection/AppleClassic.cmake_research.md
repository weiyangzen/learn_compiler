# Research: sources/cmake/Tests/RunCMake/LinkerSelection/AppleClassic.cmake

## Purpose
This CMake script encodes a focused `LinkerSelection` test case. It uses commands such as `enable_language, set, add_executable, target_link_libraries, if` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, add_executable, target_link_libraries, if, endif`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, add_executable, target_link_libraries, if, endif` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `main.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkerSelection` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, add_executable, target_link_libraries, if, endif`. Companion artifacts mentioned in-file: `main.c`. File snapshot: enable_language(C) set(CMAKE_LINKER_TYPE APPLE_CLASSIC) add_executable(main main.c)
