# Research: sources/cmake/Source/CTest/cmCTestTestCommand.cxx

## Purpose
This file implements the `ctest_test` command adapter. It parses test-stage arguments, optionally loads a test preset, resolves timeout/load/resource configuration, applies filters and scheduling options to a `cmCTestTestHandler`, and hands execution off to the generic handler-command framework.

## Important APIs/Data Structures
- `TestArguments` is defined in the header and filled by `MakeTestParser`.
- `InitializeHandler` is the main logic layer; `InitializeActualHandler` defaults to `cmCTestTestHandler`.
- Supports presets via `cmCMakePresetsGraph::TestPreset`.
- Configures handler fields such as `TestOptions`, `ParallelLevel`, `Repeat`, `ResourceSpecFile`, JUnit output, and test load.

## Control Flow
- If `PRESET` is given, the code reads project presets from the source directory or an explicit presets file, resolves the named test preset, and errors out with formatted preset messages on failure.
- It computes the effective default timeout from `CTEST_TEST_TIMEOUT`, then falls back to `CTest->GetTimeOut()` and finally ten minutes.
- Preset-derived options are applied first, including execution jobs, repeat mode, and test load, and then explicitly provided `ctest_test()` arguments override conflicting preset values.
- It resolves resource-spec file, stop-time, labels-for-subprojects, JUnit output file, and test-load precedence (`TEST_LOAD`, `CTEST_TEST_LOAD`, command-line `--test-load`).
- Finally it sets quiet mode and returns the configured handler.

## Dependencies
- Depends on argument-parser infrastructure, preset graph parsing, `cmCTestTestHandler`, `cmJSONState`, and many `cmSystemTools`/string helpers.
- Uses both makefile variables and `cmCTest` process-wide settings for precedence resolution.

## Integration Points
- This command is the script-facing frontend to the test stage and the main source of scheduler configuration for `cmCTestMultiProcessHandler`.
- Preset integration lets modern `CMakePresets.json` execution settings flow into old-style CTest scripts.
- `InitializeActualHandler` provides an extension seam for subclasses to substitute specialized test handlers.

## Risks
- Configuration precedence is layered across presets, command arguments, makefile variables, and process-global defaults; regressions here can be subtle.
- Invalid numeric strings for test load only warn and coerce to zero, which may silently change scheduling behavior.
- Preset resolution depends on `CTEST_SOURCE_DIRECTORY`; missing or wrong source directory will break preset-driven scripts.

## Test/Build Signals
- High-value tests include preset resolution, explicit-argument override of preset values, test-load precedence, resource-spec propagation, stop-time handling, and JUnit output configuration.
- Warning paths for invalid `TEST_LOAD` and `CTEST_TEST_LOAD` are externally observable.
