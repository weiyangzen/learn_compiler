# Research: sources/cmake/Tests/RunCMake/IntermediateDirStrategy/ShortObjectDoesntChangeInstall-install-check.cmake

## Purpose
This post-run verification script validates the `ShortObjectDoesntChangeInstall-install` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `set, if, endif, list`. Key variables referenced: `RunCMake_TEST_BINARY_DIR, subdir, ext_suffix, CMAKE_C_OUTPUT_EXTENSION, path`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `if, endif, list` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `IntermediateDirStrategy` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `ShortObjectDoesntChangeInstall-install-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, if, endif, list`. File snapshot: set(subdir "subdir/") set(ext_suffix ".c") if (RunCMake_GENERATOR MATCHES "(Visual Studio|Xcode)")
