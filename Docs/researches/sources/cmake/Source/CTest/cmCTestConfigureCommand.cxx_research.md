# Research: sources/cmake/Source/CTest/cmCTestConfigureCommand.cxx

## Purpose
Implements the script command `ctest_configure(...)`. It constructs or consumes a configure command, runs it in the build tree, logs output, and writes the Configure dashboard XML result including instrumentation snippets.

## Important APIs/Data Structures
- Local helper `ConstructConfigureCommand(...)` assembles a `cmake -S ... -B ...` command from source/build directories, generator settings, options, and presets.
- `ExecuteConfigure(...)` performs validation, command execution, result logging, and XML emission.
- `InitialPass(...)` parses `OPTIONS`, `PRESET`, and `PRESETS_FILE` into `ConfigureArguments`.
- Uses `cmCMakePresetsGraph::ConfigurePreset` for preset resolution.

## Control Flow
`InitialPass()` parses arguments and invokes `ExecuteConfigure()`. That method resolves build/source directories from explicit arguments or `CTEST_*` variables, verifies that the source directory contains `CMakeLists.txt`, normalizes the presets file path, and either uses `CTEST_CONFIGURE_COMMAND` directly or calls `ConstructConfigureCommand()`.

`ConstructConfigureCommand()` assembles a `cmake` invocation, optionally resolves a configure preset to validate generator/build-dir coverage, appends launcher, generator-platform/toolset, and `OPTIONS` arguments, and injects `CMAKE_BUILD_TYPE` when needed for single-config generators.

Back in `ExecuteConfigure()`, the command is printed or executed, the build directory is created if necessary, output is captured via `CTest->RunMakeCommand`, optional return-variable storage is updated, and `Configure.xml` is written with timestamps, command text, raw log, status code, subprojects, and instrumentation timing snippets.

## Dependencies
- `cmArgumentParser`, `cmCMakePresetsGraph`, `cmGlobalGenerator`, `cmake`, and `cmMakefile`.
- CTest runtime/logging/XML support.
- `cmGeneratedFileStream`, `cmXMLWriter`, and instrumentation/JSON helpers.
- `cmSystemTools` and `cmList` for command assembly.

## Integration Points
- Consumes script variables like `CTEST_SOURCE_DIRECTORY`, `CTEST_BINARY_DIRECTORY`, `CTEST_CMAKE_GENERATOR`, `CTEST_CMAKE_GENERATOR_PLATFORM`, `CTEST_CMAKE_GENERATOR_TOOLSET`, `CTEST_CONFIGURATION_TYPE`, and `CTEST_CONFIGURE_COMMAND`.
- Shares CTest's generic log-file and resulting-XML infrastructure.
- Preset support ties `ctest_configure()` to modern `CMakePresets.json`.

## Risks
- Command assembly mixes explicit options, preset behavior, generator-specific logic, and legacy script variables, so precedence bugs are easy to introduce.
- The helper validates only some preset-derived properties; malformed option combinations can still survive into runtime failure.
- XML result generation is coupled to successful log/result file creation, making filesystem issues part of configure-step failure modes.

## Test/Build Signals
Valuable signals are script tests for direct-command mode, constructed-command mode, configure presets, single-config build-type injection, `ShowOnly` behavior, invalid source directories, and resulting XML contents including status and instrumentation data.
