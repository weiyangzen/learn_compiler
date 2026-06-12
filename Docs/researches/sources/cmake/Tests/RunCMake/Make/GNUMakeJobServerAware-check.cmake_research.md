# Research: sources/cmake/Tests/RunCMake/Make/GNUMakeJobServerAware-check.cmake

## Purpose
This post-run verification script validates the `GNUMakeJobServerAware` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Defined macros/functions: `check`. Primary CMake commands: `set, function, file, list, if, message, endif, endfunction`. Key variables referenced: `RunCMake_BINARY_DIR, BUILD_DIR, target, regex`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `function, file, list, if, message` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `Make` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `GNUMakeJobServerAware-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `set, function, file, list, if, message`. File snapshot: set(BUILD_DIR "${RunCMake_BINARY_DIR}/GNUMakeJobServerAware-build") function(check target regex) file(STRINGS ${BUILD_DIR}/${target} lines
