# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/ExcludeFromAll-build1-check.cmake

## Purpose
This post-run verification script validates the `ExcludeFromAll-build1` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `if, set, return, endif`. Key variables referenced: `RunCMake_TEST_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `set, return, endif` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/iface.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `InterfaceLibrary` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `ExcludeFromAll-build1-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `if, set, return, endif`. Companion artifacts mentioned in-file: `/iface.txt`. File snapshot: if(EXISTS "${RunCMake_TEST_BINARY_DIR}/iface.txt") set(RunCMake_TEST_FAILED "iface target built as part of 'all'") return()
