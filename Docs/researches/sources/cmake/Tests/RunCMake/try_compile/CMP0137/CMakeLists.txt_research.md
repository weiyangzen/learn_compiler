# Research: sources/cmake/Tests/RunCMake/try_compile/CMP0137/CMakeLists.txt

## Purpose
Top-level or auxiliary CMake entry point for the `CMP0137` RunCMake scenario set. It provides the project shell that includes or configures sibling test scripts.

## Important APIs/Data Structures
The main APIs are `cmake_minimum_required(...)`, `project(...)`, `file(...)`, `message(...)`; `RunCMake_TEST` often selects which sibling script gets included or which project branch is active.

## Control Flow
Control flow is configure-time only. The file establishes a minimal project, applies any per-test policy/version setup, and then includes or references the scenario named by the current RunCMake driver variables. Structure preview: cmake_minimum_required(VERSION 3.23) project(TestCMP0137 NONE) file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/info.cmake" " message(STATUS \"CMAKE_ENABLE_EXPORTS='${CMAKE_ENABLE_EXPORTS}'\") message(STATUS \"FOO='${FOO}'\") ")

## Dependencies
Depends on sibling `.cmake` scenario files, the top-level RunCMake harness variables, and the languages/toolchains enabled by the project declaration.

## Integration Points
This file is the configure-time bridge between the generic RunCMake driver and the concrete scenario scripts stored next to it.

## Risks
Small changes to project declaration, policy versioning, or include order can change downstream diagnostics and invalidate many expectation fixtures at once.

## Test/Build Signals
Primary build/configure signal for the directory: if this file misroutes `RunCMake_TEST` or changes enabled languages, most sibling cases stop representing the intended behavior.
