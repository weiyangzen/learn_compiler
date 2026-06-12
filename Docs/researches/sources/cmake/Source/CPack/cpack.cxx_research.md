# Research: sources/cmake/Source/CPack/cpack.cxx

## Purpose
Implements the `cpack` command-line executable. It parses CLI and preset inputs, loads CPack configuration through the embedded CMake interpreter, instantiates requested generators, and drives `DoPackage()` for each selected backend.

## Important APIs/Data Structures
- `main()` owns the full CLI lifecycle.
- Local helpers: `cpackProgressCallback()` and `makeGeneratorDocs()`.
- Uses `cmCommandLineArgument` descriptors to parse flags like `-G`, `-D`, `--config`, `--preset`, and tracing/verbosity switches.
- Builds a `cmake` instance in `cmState::Role::CPack`, a `cmGlobalGenerator`, and a `cmMakefile` to interpret configuration files.
- Uses `cmCPackGeneratorFactory` to list and create concrete generator instances.
- `cmCMakePresetsGraph` resolves package presets and associated configure presets.

## Control Flow
`main()` normalizes command-line encoding, initializes libuv/CMake resources, and prepares logging. It parses arguments into local settings plus a dictionary of `-D` definitions, then optionally resolves package presets, imports preset environment variables, and merges preset defaults into the command-line state.

If not serving help output, it loads core system modules, resolves the effective `CPackConfig.cmake`, injects overrides such as generator, package name/version/vendor/directory, and copies `CPACK_MODULE_PATH` into `CMAKE_MODULE_PATH`. It then splits `CPACK_GENERATOR`, loops over each requested generator, creates the corresponding `cmCPackGenerator`, initializes it, validates that install content is specified, repairs `CPACK_PACKAGE_VERSION` if only major/minor/patch are present, and calls `DoPackage()`. Help requests instead build documentation sections and print them.

## Dependencies
- Core CMake infrastructure: `cmake`, `cmMakefile`, `cmGlobalGenerator`, snapshots/state, module loading.
- Presets and JSON support: `cmCMakePresetsArgs`, `cmCMakePresetsGraph`, `cmJSONState`.
- CPack infrastructure: `cmCPackGeneratorFactory`, `cmCPackLog`, generator subclasses.
- CLI/doc helpers: `cmCommandLineArgument`, `cmDocumentation`, `cmsys::Encoding`.

## Integration Points
- Reads `CPackConfig.cmake`, CMake system modules, package presets, and many command-line overrides.
- Instantiates backend generators purely through the factory, making generator registration central to `cpack` behavior.
- Shares the embedded `cmake` interpreter with scripts and template configuration executed during packaging.

## Risks
- The CLI is a high-fan-in entry point; argument parsing, preset resolution, config-file loading, and generator creation all interact, so regression scope is broad.
- The executable mutates process environment for preset-provided variables and working directories, which can affect downstream script evaluation.
- Validation is partly late-bound; missing install content or invalid generator names are only caught after considerable setup.

## Test/Build Signals
Strong signals include `cpack --help`, `--list-presets`, preset-driven packaging, multi-generator runs, and failure reporting for missing config files or invalid generator names. Build confidence also depends on end-to-end smoke tests that verify CLI overrides actually reach generator option state.
