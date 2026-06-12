# Research: sources/cmake/Source/cmGlobalVisualStudio7Generator.cxx

## Purpose
Implements the legacy Visual Studio 7-style global generator behavior that underpins older IDE-based generators. The file handles IDE command discovery, build command formation, Intel Fortran integration, environment setup, and a few generation-time defaults.

## Important APIs/Data Structures
- `cmVS7ExtraFlagTable` maps command-line flags to IDE options, especially for precompiled headers, exception handling, and whole-program optimization.
- The constructor initializes IDE-command caching flags, assembler feature booleans, and the extra flag table.
- `GetIntelProjectVersion()` reads the Intel Fortran plugin registry entry and normalizes plugin versions to project-file versions such as `11.0` or `9.10`.
- `EnableLanguage(...)` seeds generator definitions like `CMAKE_GENERATOR_RC`, `CMAKE_GENERATOR_NO_COMPILER_ENV`, and default multi-config types, then persists `CMAKE_MSVCIDE_RUN_PATH` into the cache when present.
- `FindMakeProgram(...)`, `GetDevEnvCommand()`, and `FindDevEnvCommand()` resolve the Visual Studio command-line IDE executable via registry probing.
- `GenerateBuildCommand(...)` converts target/config requests into `devenv`-style solution build commands and normalizes `clean` to `ALL_BUILD /clean`.
- `CreateLocalGenerator(...)` instantiates `cmLocalVisualStudio7Generator`.
- `SetSystemName(...)` exports `CMAKE_VS_INTEL_Fortran_PROJECT_VERSION` before deferring to the base class.
- `AppendDirectoryForConfig(...)` and `Encoding()` provide minor path and encoding policy hooks.

## Control Flow
Configuration begins with `EnableLanguage`, which establishes generator-wide definitions and caches environment-derived run-path state. When CMake needs a build tool, `FindMakeProgram` resolves or caches `devenv.com`. Build invocation requests flow through `GenerateBuildCommand`, which chooses the effective make program, forces `devenv` if the user points at `msbuild`, creates one command per requested target, and applies the VCExpress output-forwarding workaround when needed.

## Dependencies
- Inherits from `cmGlobalVisualStudioGenerator`.
- Depends on Windows registry access through `cmSystemTools` and `<windows.h>`.
- Uses `cmLocalVisualStudio7Generator`, `cmGeneratorTarget`, `cmTarget`, and related generator/model classes from the CMake build graph.
- Uses `cmGeneratedFileStream`, `cmList`, and `cmVisualStudioGeneratorOptions` for support tasks and flag mapping.

## Integration Points
- The generated `CMAKE_VS_DEVENV_COMMAND` definition is consumed by other configuration or build-launch logic.
- `CMAKE_MSVCIDE_RUN_PATH` cache persistence supports custom commands executed from inside the VS IDE environment.
- `GetIntelProjectVersion` integrates Intel Fortran plugin data into project generation for Fortran-enabled targets.
- Later VS8+ generators inherit and refine this behavior rather than replacing it entirely.

## Risks
- Registry-based executable discovery can silently fall back to bare `devenv.com`, which may work only if `PATH` is configured correctly.
- Forcing `msbuild` requests back to `devenv` preserves compatibility for this generator family but may surprise callers expecting true `msbuild` semantics.
- Intel plugin version normalization contains historical hardcoded mappings that may be difficult to validate on newer systems.

## Test/Build Signals
- Configuration signal: enabling languages should define standard multi-config values and VS-specific cache entries.
- Environment signal: `CMAKE_MSVCIDE_RUN_PATH` should survive configure if the environment variable is set.
- Build signal: generated build commands should target the `.sln` file with `/build` or `/clean` and default to `Debug` when no config is provided.
- Encoding signal: generated VS7-family files use UTF-8 text according to `Encoding()`.
