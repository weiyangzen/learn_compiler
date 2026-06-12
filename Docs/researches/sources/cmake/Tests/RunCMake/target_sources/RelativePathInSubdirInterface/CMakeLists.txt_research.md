# Research: sources/cmake/Tests/RunCMake/target_sources/RelativePathInSubdirInterface/CMakeLists.txt

## Purpose
Top-level or auxiliary CMake entry point for the `RelativePathInSubdirInterface` RunCMake scenario set. It provides the project shell that includes or configures sibling test scripts.

## Important APIs/Data Structures
The main APIs are `target_sources(...)`; `RunCMake_TEST` often selects which sibling script gets included or which project branch is active.

## Control Flow
Control flow is configure-time only. The file establishes a minimal project, applies any per-test policy/version setup, and then includes or references the scenario named by the current RunCMake driver variables. Structure preview: target_sources(iface INTERFACE subdir_empty_1.cpp "${CMAKE_CURRENT_LIST_DIR}/subdir_empty_2.cpp" ../empty_1.cpp "${CMAKE_CURRENT_LIST_DIR}/../empty_2.cpp")

## Dependencies
Depends on sibling `.cmake` scenario files, the top-level RunCMake harness variables, and the languages/toolchains enabled by the project declaration.

## Integration Points
This file is the configure-time bridge between the generic RunCMake driver and the concrete scenario scripts stored next to it.

## Risks
Small changes to project declaration, policy versioning, or include order can change downstream diagnostics and invalidate many expectation fixtures at once.

## Test/Build Signals
Primary build/configure signal for the directory: if this file misroutes `RunCMake_TEST` or changes enabled languages, most sibling cases stop representing the intended behavior.
