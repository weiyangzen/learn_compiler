# Research: sources/cmake/Tests/RunCMake/Instrumentation/project/CMakeLists.txt

## Purpose
This top-level test list configures the `project` RunCMake fixture. It establishes the minimum CMake context and exposes the directory to the harness.

## Important APIs/Data Structures
Primary CMake commands: `cmake_minimum_required, project, enable_testing, if, include, endif, add_executable, add_library`. Key variables referenced: `INSTRUMENT_COMMAND_FILE, CMAKE_COMMAND, CMAKE_CURRENT_BINARY_DIR, CMAKE_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `project, enable_testing, if, include, endif` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${INSTRUMENT_COMMAND_FILE}`. Referenced companion files: `main.c, lib.c, shell_redirect.txt, /shell_redirect.in, shell_redirect.in, /dummy.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `project` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, project, enable_testing, if, include, endif`. Companion artifacts mentioned in-file: `main.c, lib.c, shell_redirect.txt, /shell_redirect.in, shell_redirect.in, /dummy.c`. File snapshot: cmake_minimum_required(VERSION 4.3) project(instrumentation C) enable_testing()
