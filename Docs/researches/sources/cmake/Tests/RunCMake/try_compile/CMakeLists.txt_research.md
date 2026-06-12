# Research: sources/cmake/Tests/RunCMake/try_compile/CMakeLists.txt

## Purpose
Top-level or auxiliary CMake entry point for the `try_compile` RunCMake scenario set. It provides the project shell that includes or configures sibling test scripts.

## Important APIs/Data Structures
The main APIs are `cmake_minimum_required(...)`, `if(...)`, `cmake_policy(...)`, `elseif(...)`, `endif(...)`, `project(...)`, `include(...)`; `RunCMake_TEST` often selects which sibling script gets included or which project branch is active.

## Control Flow
Control flow is configure-time only. The file establishes a minimal project, applies any per-test policy/version setup, and then includes or references the scenario named by the current RunCMake driver variables. Structure preview: cmake_minimum_required(VERSION 3.10) if(RunCMake_TEST STREQUAL "CMP0066") cmake_policy(VERSION 3.6) # old enough to not set CMP0066 elseif(RunCMake_TEST STREQUAL "CMP0067") cmake_policy(VERSION 3.7) # old enough to no...

## Dependencies
Depends on sibling `.cmake` scenario files, the top-level RunCMake harness variables, and the languages/toolchains enabled by the project declaration.

## Integration Points
This file is the configure-time bridge between the generic RunCMake driver and the concrete scenario scripts stored next to it.

## Risks
Small changes to project declaration, policy versioning, or include order can change downstream diagnostics and invalidate many expectation fixtures at once.

## Test/Build Signals
Primary build/configure signal for the directory: if this file misroutes `RunCMake_TEST` or changes enabled languages, most sibling cases stop representing the intended behavior.
