# Research: sources/cmake/Tests/RunCMake/LinkStatic/STATIC_LIBRARY_OPTIONS-genex-check.cmake

## Purpose
This post-run verification script validates the `STATIC_LIBRARY_OPTIONS-genex` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `if, set, endif, string`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `set, endif, string` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `LinkStatic` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `STATIC_LIBRARY_OPTIONS-genex-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `if, set, endif, string`. File snapshot: if (NOT actual_stdout MATCHES "BADFLAG_RELEASE") set (RunCMake_TEST_FAILED "Not found expected 'BADFLAG_RELEASE'.") endif()
