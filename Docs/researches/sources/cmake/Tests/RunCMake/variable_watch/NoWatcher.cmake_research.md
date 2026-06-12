# Research: sources/cmake/Tests/RunCMake/variable_watch/NoWatcher.cmake

## Purpose
This file is a RunCMake test script for RunCMake `variable_watch()` coverage. Its role is to invoke a small CMake scenario and let companion fixture files lock down the expected behavior.

## Important APIs/Data Structures
- Core CMake commands: `function`, `message`, `endfunction`, `variable_watch`, `set`.
- Key variables/properties: no long-lived variables are declared, so the important state is carried by command arguments.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `function()`, then `message()`, then continues through `endfunction()`, `variable_watch()`, `set()`, `variable_watch()`. The main branching points are 1 `function()` block.

## Dependencies
- Local file dependencies visible from the same subset: `NoWatcher-stderr.txt`, `CMakeLists.txt`, `ModifiedAccess-stderr.txt`, `ModifiedAccess.cmake`, `ModifyWatchInCallback.cmake`, `RaiseInParentScope-stderr.txt`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `NoWatcher-stderr.txt`, `CMakeLists.txt`, `ModifiedAccess-stderr.txt`, `ModifiedAccess.cmake`, `ModifyWatchInCallback.cmake`, `RaiseInParentScope-stderr.txt`.
- At the suite level, it contributes to RunCMake `variable_watch()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
