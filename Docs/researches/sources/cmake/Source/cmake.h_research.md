# Research: sources/cmake/Source/cmake.h

## Purpose

`cmake.h` declares the top-level `cmake` orchestration class that represents one CMake invocation. It is the public control surface used by the CLI frontend and by GUI-style callers to configure source/build directories, parse cache-affecting arguments, choose generators, run configure/generate/build/install/open/workflow flows, and expose stateful services such as messaging, tracing, File API, instrumentation, and cache access.

## Important APIs/data structures

- `class cmake`: central coordinator for one invocation, constructed with a `cmState::Role` and optional `TryCompile` mode.
- `enum WorkingMode`: legacy-facing mode taxonomy covering normal, script, help, and find-package operation.
- `enum class CommandFailureAction`: controls whether command failures are fatal or only affect exit code propagation.
- `struct GeneratorInfo`: normalized description of registered generators, including aliasing and platform/toolset support.
- `struct FileExtensions`: keeps both ordered and hashed extension sets so extension classification can preserve precedence while supporting fast membership tests.
- `InstalledFilesMap`: maps install destinations to `cmInstalledFile` objects used during install metadata tracking.
- State-bearing members:
  - `std::unique_ptr<cmState> State`
  - `cmStateSnapshot CurrentSnapshot`
  - `std::unique_ptr<cmMessenger> Messenger`
  - `std::unique_ptr<cmGlobalGenerator> GlobalGenerator`
  - `std::unique_ptr<cmFileTimeCache> FileTimeCache`
  - optional non-bootstrap services such as `VariableWatch`, `FileAPI`, `Instrumentation`, `ConfigureLog`, and profiling output.
- High-value methods:
  - directory and generator setup: `SetHomeDirectory`, `SetHomeOutputDirectory`, `CreateGlobalGenerator`, `CreateAndSetGlobalGenerator`, `SetGlobalGenerator`
  - main execution: `Run`, `Configure`, `ActualConfigure`, `Generate`, `Build`, `Open`, `Workflow`
  - cache and script processing: `LoadCache`, `SaveCache`, `DeleteCache`, `SetArgs`, `SetCacheArgs`, `ProcessCacheArg`, `ReadListFile`, `PreLoadCMakeFiles`
  - diagnostics/tracing: `IssueMessage`, `IssueDiagnostic`, `SetTrace`, `SetTraceFile`, `AddTraceSource`, `RunCheckForUnusedVariables`
  - integration helpers: `InitializeFileAPI`, `InitializeInstrumentation`, `GetGeneratorsDocumentation`, `GetSystemInformation`.

## Control flow

The header defines the intended lifecycle rather than implementing it. The documented GUI flow is: create `cmake`, set directories/generator/command, load cache, apply cache arguments, configure, allow edits, then generate. The method layout mirrors that lifecycle:

- frontends call `SetArgs` to classify CLI options and establish source/build/generator intent
- `Run` performs role-sensitive setup, cache loading, preset handling, script execution, and project configure/generate orchestration
- `Configure` and `ActualConfigure` separate diagnostic-state persistence from real configure work
- `Generate` is a second-stage operation after configure
- non-configure subcommands route through dedicated entry points (`Build`, `Open`, `Workflow`).

The presence of both public entry points and many protected/private helpers indicates the class is deliberately split between external API methods and internal orchestration phases.

## Dependencies

- Core engine/state: `cmState`, `cmStateSnapshot`, `cmMakefile`, `cmGlobalGenerator`, `cmGlobalGeneratorFactory`
- diagnostics and messaging: `cmDiagnostics`, `cmDiagnosticContext`, `cmMessenger`, `cmMessageType`
- cache/listfile/install support: `cmListFileCache`, `cmInstalledFile`, `cmGeneratedFileStream`
- build command plumbing: `cmBuildArgs`, `cmBuildOptions`
- optional non-bootstrap subsystems: presets graph, JSON, File API, configure log, instrumentation, profiling, SARIF
- standard containers and string utilities for long-lived invocation state.

The conditional compilation blocks are important: this interface shrinks in bootstrap builds, so callers must not assume presets, JSON capability reporting, File API, or instrumentation exist in all builds.

## Integration points

- `cmakemain.cxx` uses this class as the main CLI backend.
- Generators plug in through factory registration and `CreateGlobalGenerator`.
- Script and project commands are registered into `cmState` via `AddScriptingCommands` and `AddProjectCommands`.
- File API and instrumentation are lazily initialized and then consulted during configure/generate/build/workflow operations.
- GUIs and wrappers can attach a progress callback through `SetProgressCallback`.
- Messaging consumers integrate through `cmMessenger` and trace redirection APIs.
- Build/install/open/workflow commands reuse the same class rather than separate executables, so this header is the contract binding all those subcommands together.

## Risks

- The class is highly stateful; incorrect call ordering can leave directory, generator, or diagnostic state inconsistent.
- Bootstrap and non-bootstrap builds diverge materially, which can cause accidental dependency on unavailable subsystems.
- Generator/platform/toolset settings are sticky and have explicit “set” flags, so partial reconfiguration logic must respect prior state.
- CLI unused-variable tracking is embedded in the same object as cache mutation, making error-reporting behavior sensitive to when entries are added or unwatched.
- The class owns many loosely coupled subsystems, so regressions in one path can affect unrelated modes like `--build` or `-P`.

## Test/build signals

- The interface explicitly exposes bootstrap-sensitive methods and `#ifndef CMAKE_BOOTSTRAP` guards, signaling that build configurations are a major compatibility axis.
- The presence of dedicated entry points for `Build`, `Open`, and `Workflow` suggests separate command-path coverage is required beyond normal configure/generate tests.
- `GetIsInTryCompile`, debugger hooks, trace APIs, and profiling RAII helpers show that tests likely need to cover specialized execution modes, not just successful project configuration.
- Public cache methods and generator documentation helpers are also good signals for unit/integration tests because they can be exercised without a full build graph.
