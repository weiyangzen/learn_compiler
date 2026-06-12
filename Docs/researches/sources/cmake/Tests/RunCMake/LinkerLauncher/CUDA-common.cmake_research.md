# Research: sources/cmake/Tests/RunCMake/LinkerLauncher/CUDA-common.cmake

## Purpose
This CMake script encodes a focused `LinkerLauncher` test case. It uses commands such as `cmake_policy, enable_language, set, add_executable` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, enable_language, set, add_executable`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `enable_language, set, add_executable` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `main.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkerLauncher` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, enable_language, set, add_executable`. Companion artifacts mentioned in-file: `main.c`. File snapshot: cmake_policy(SET CMP0104 NEW) enable_language(CUDA) set(CMAKE_VERBOSE_MAKEFILE TRUE)
