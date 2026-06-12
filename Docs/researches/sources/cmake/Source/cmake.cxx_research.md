# Research: sources/cmake/Source/cmake.cxx

## Purpose

`cmake.cxx` provides the implementation of the `cmake` class declared in `cmake.h`. It is the real orchestration layer for CMake invocations: argument interpretation, generator selection, cache and preset reconciliation, configure/generate execution, build/open/workflow subcommands, File API and instrumentation integration, and final persistence of cache and generated metadata.

## Important APIs/data structures

- Constructor `cmake::cmake(...)` initializes invocation-wide services, command sets, presets, console behavior, and source/header extension tables.
- Capability/reporting methods:
  - `ReportVersionJson`, `ReportCapabilitiesJson`, `ReportCapabilities`
- CLI and preset processing:
  - `SetArgs`
  - `SetCacheArgs`
  - `SetArgsFromPreset`
  - `ProcessPresetVariables`, `ProcessPresetEnvironment`
- Core orchestration:
  - `Run`
  - `Configure`
  - `ActualConfigure`
  - `Generate`
- Cache and filesystem helpers:
  - `LoadCache`, `SaveCache`, `DeleteCache`, `FindCacheFile`
  - `DoPreConfigureChecks`, `CheckBuildSystem`, `HandleDeleteCacheVariables`
- Generator management:
  - `CreateAndSetGlobalGenerator`
  - `EvaluateDefaultGlobalGenerator`
  - `CreateDefaultGlobalGenerator`
  - `AddDefaultGenerators`
- Additional command paths:
  - `Build`
  - `Open`
  - `Workflow`
  - `GetSystemInformation`
- Key state structures used heavily in this file:
  - `CurrentSnapshot` and `State`
  - `GlobalGenerator`
  - `FileAPI`, `Instrumentation`, `ConfigureLog`
  - preset maps `UnprocessedPresetVariables` and `UnprocessedPresetEnvironment`
  - extension tables, generator/toolset/platform fields, and unused-CLI tracking.

## Control flow

The top-level flow is centered on `cmake::Run`.

- `Run` starts by calling `SetArgs`, which parses command-line intent, picks roles, resolves source/build directories, creates generators when `-G` is present, and configures preset/profiling/tracing/debug flags.
- In project role, `Run` optionally deletes the cache for `--fresh`, loads `CMakeCache.txt`, sets SARIF defaults, then applies preset variables/environment and `SetCacheArgs`.
- Non-project roles short-circuit after script/find/help behavior; script mode returns its explicit script exit code if present.
- For normal project runs, `Run` clears `MAKEFLAGS`, loads optional `PreLoad.cmake` files, checks whether configuration is suppressed, runs build-system freshness checks, handles Fastbuild restat behavior, optionally starts the debugger, then executes `Configure` followed by `Generate`.

The configure phase is split:

- `Configure` harmonizes diagnostic state between command-line options and cached `CMAKE_DIAGNOSTIC_INIT` values, writes the resolved diagnostic state back into cache entries, and then delegates to `ActualConfigure`.
- `ActualConfigure` performs the real setup:
  - removes scratch directories
  - validates `CMakeLists` naming and source/binary directory consistency
  - creates package redirect directories
  - creates or validates the generator and its instance/platform/toolset
  - seeds cache values from environment where needed
  - resets enabled languages when not in try-compile mode
  - initializes File API, instrumentation, and configure log
  - invokes `GlobalGenerator->Configure()` through instrumentation wrappers
  - emits progress text
  - installs launcher properties for instrumentation if needed
  - saves verification scripts and cache
  - writes failed configure File API replies on errors.

The generate phase is simpler:

- `Generate` calls `GlobalGenerator->Compute()`, then `GlobalGenerator->Generate()`, optionally writes instrumentation content and GraphViz output, checks for unused CLI variables, saves cache again, writes install JSON and successful File API replies, and collects post-generate timing data.

Non-configure subcommands are also implemented here:

- `Build` resolves presets, loads the existing cache, reconstructs the cached generator, may re-run configure/generate for Visual Studio stamp-list invalidation, and delegates the actual build to `GlobalGenerator->Build`.
- `Open` reconstructs the cached generator and asks it to open the generated project.
- `Workflow` expands workflow presets into a sequence of subprocess invocations using `cmUVProcessChain`, then executes configure/build/test/package steps in order.

## Dependencies

- Generator ecosystem: multiple `cmGlobal*Generator` implementations, extra generators, and `cmExternalMakefileProjectGenerator`
- State and parsing: `cmState`, `cmMakefile`, `cmLocalGenerator`, `cmPolicies`, `cmCommandLineArgument`
- support services: `cmMessenger`, `cmFileTimeCache`, `cmWorkingDirectory`, `cmSystemTools`
- optional rich integrations:
  - presets via `cmCMakePresetsGraph`
  - File API via `cmFileAPI`
  - configure logs via `cmConfigureLog`
  - instrumentation via `cmInstrumentation` and `cmInstrumentationQuery`
  - profiling via `cmMakefileProfilingData`
  - SARIF output
  - debugger adapter/pipe connection
- platform-specific dependencies:
  - Visual Studio discovery and registry logic on Windows
  - stack-limit adjustment on Apple hosts.

## Integration points

- `cmakemain.cxx` dispatches most user-visible command modes into these methods.
- `cmState` and `cmStateSnapshot` are mutated throughout argument parsing, configure, and build logic; this file is a major owner of top-level state transitions.
- `cmGlobalGenerator` is the main downstream integration point for configure/generate/build/open behavior.
- File API queries/replies are initialized before configure and finalized after configure/generate.
- Presets bridge project metadata into runtime cache variables, environment variables, generator selection, tracing, diagnostics, and workflow execution.
- Instrumentation hooks wrap configure, generate, build, install, and workflow edges, so observability is built into the orchestration layer rather than the generators.
- Messenger and variable-watch integrations feed diagnostics, stack context, SARIF, and unused-CLI reporting outward.

## Risks

- `SetArgs` and `SetCacheArgs` intentionally split command-line handling; bugs in their interaction can mis-order generator, preset, or cache decisions.
- Cache/generator consistency checks are strict. Any mismatch in source directory, project file name, generator, platform, or toolset becomes a hard failure, so compatibility changes here are high impact.
- Configure behavior is heavily role-dependent and macro-guarded; regressions can affect bootstrap, script mode, try-compile, or Visual Studio regeneration in different ways.
- The default generator selection logic includes platform-specific probing and a hardcoded Visual Studio 18 2026 name, which is sensitive to host-environment assumptions.
- Build and workflow reuse the same class state machinery as configure, so shared mutable state can create subtle cross-mode defects.
- File API, instrumentation, debugger, SARIF, and profiling are all optional layers wrapped around the same core control flow; failures in one support subsystem can abort otherwise valid operations.

## Test/build signals

- Explicit `#if !defined(CMAKE_BOOTSTRAP)` branches signal a required test matrix between bootstrap and full-featured builds.
- `DoPreConfigureChecks`, generator mismatch checks, and cache deletion/reload paths are strong indicators that reconfigure and migration scenarios are important integration tests.
- `CheckBuildSystem`, stamp-file helpers, and Visual Studio regeneration logic show build-time re-entry behavior is part of the supported contract.
- `Build`, `Open`, and `Workflow` each reconstruct state from an existing cache, so tests should cover command behavior against pre-generated build trees.
- File API reply selection for failed configure/failed generate/success cases indicates observable artifacts that tests can assert on.
- Unused CLI diagnostics, trace output, and preset-environment printing expose user-facing behaviors likely covered by CLI regression tests.
