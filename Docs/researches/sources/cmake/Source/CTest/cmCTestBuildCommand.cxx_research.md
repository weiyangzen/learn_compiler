# Research: sources/cmake/Source/CTest/cmCTestBuildCommand.cxx

## Purpose
Implements the script command `ctest_build(...)`. It parses build-specific arguments, resolves the effective build command from explicit settings, build presets, or CMake generator metadata, and wires up `cmCTestBuildHandler`.

## Important APIs/Data Structures
- `InitialPass(...)` binds script arguments into `BuildArguments`.
- `InitializeHandler(...)` constructs `cmCTestBuildHandler`, resolves build configuration/flags/target, and sets the `MakeCommand` CTest configuration entry.
- `ProcessAdditionalValues(...)` exports total error and warning counts back into script variables requested by `NUMBER_ERRORS` and `NUMBER_WARNINGS`.
- Uses `cmCMakePresetsGraph::BuildPreset` when `PRESET` is specified.

## Control Flow
Argument parsing first materializes `BuildArguments`. `InitializeHandler()` then chooses build configuration by precedence: explicit `CONFIGURATION`, `CTEST_BUILD_CONFIGURATION`, `CTest` config type, and optionally the preset/build-generator path. If `CTEST_BUILD_COMMAND` is set it wins outright. Otherwise, a build preset produces a `cmake --build . --preset ...` command, or a configured CMake generator emits a native build command through `GenerateCMakeBuildCommand()`. If neither path is available, the command errors out.

After the command is resolved, the method propagates `UseLaunchers` and `LabelsForSubprojects`, sets quiet mode on the handler, and returns it. After execution, `ProcessAdditionalValues()` writes aggregate warning/error counts back into the script makefile.

## Dependencies
- `cmCTestBuildHandler` and `cmCTestGenericHandler`.
- `cmArgumentParser`, `cmCMakePresetsGraph`, `cmGlobalGenerator`, `cmake`, and `cmMakefile`.
- `cmSystemTools` and string helpers for preset path normalization and command assembly.

## Integration Points
- Integrates the scripted `ctest_build()` command with the generic handler-command framework inherited from `cmCTestHandlerCommand`.
- Consumes CTest script variables like `CTEST_BUILD_COMMAND`, `CTEST_BUILD_CONFIGURATION`, `CTEST_BUILD_FLAGS`, `CTEST_BUILD_TARGET`, `CTEST_CMAKE_GENERATOR`, and launcher/subproject settings.
- Hands execution to `cmCTestBuildHandler`, which owns logging, scraping, and XML generation.

## Risks
- Command resolution spans three sources of truth: explicit build command, presets, and generator-derived commands. Priority regressions here would change behavior broadly.
- Preset handling assumes a valid source directory and readable presets file.
- Exporting error/warning counts after execution depends on the handler type remaining exactly `cmCTestBuildHandler`.

## Test/Build Signals
Good signals are `ctest_build()` script tests covering explicit command mode, preset mode, generator-derived mode, bad preset names, launcher propagation, and correct population of `NUMBER_ERRORS`/`NUMBER_WARNINGS`.
