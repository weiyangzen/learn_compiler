# Research: sources/cmake/Tests/RunCMake/variable_watch/RunCMakeTest.cmake

## Purpose
This file is a RunCMake test script for RunCMake `variable_watch()` coverage. Its role is to invoke a small CMake scenario and let companion fixture files lock down the expected behavior.

## Important APIs/Data Structures
- Core CMake commands: `include`, `run_cmake`.
- Key variables/properties: no long-lived variables are declared, so the important state is carried by command arguments.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `include()`, then `run_cmake()`, then continues through `run_cmake()`, `run_cmake()`, `run_cmake()`, `run_cmake()`.

## Dependencies
- Included CMake modules/fragments: `RunCMake`.
- Local file dependencies visible from the same subset: `CMakeLists.txt`, `ModifiedAccess-stderr.txt`, `ModifiedAccess.cmake`, `ModifyWatchInCallback.cmake`, `NoWatcher-stderr.txt`, `NoWatcher.cmake`.

## Integration Points
- This file is the directory-level driver that the broader RunCMake harness executes to enumerate individual cases.
- Closest same-subset handoff points: `CMakeLists.txt`, `ModifiedAccess-stderr.txt`, `ModifiedAccess.cmake`, `ModifyWatchInCallback.cmake`, `NoWatcher-stderr.txt`, `NoWatcher.cmake`.
- At the suite level, it contributes to RunCMake `variable_watch()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
