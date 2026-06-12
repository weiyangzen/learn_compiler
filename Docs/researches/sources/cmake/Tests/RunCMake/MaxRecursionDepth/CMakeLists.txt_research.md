# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/CMakeLists.txt

## Purpose
This top-level test list configures the `MaxRecursionDepth` RunCMake fixture. It establishes the minimum CMake context and exposes the directory to the harness.

## Important APIs/Data Structures
Primary CMake commands: `cmake_minimum_required, if, project, endif, include`. Key variables referenced: `RunCMake_TEST, CMAKE_CURRENT_LIST_DIR, TEST_NAME`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `if, project, endif, include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/${TEST_NAME}.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MaxRecursionDepth` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, if, project, endif, include`. File snapshot: cmake_minimum_required(VERSION 3.13) if(DEFINED CMAKE_GENERATOR) project(${RunCMake_TEST} NONE)
