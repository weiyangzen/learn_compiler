# Research: sources/cmake/Source/cmMakefile.cxx

## Purpose
`cmMakefile.cxx` is the core implementation of CMake's per-directory interpreter and configuration state machine. It parses listfiles, executes commands, manages variable/policy/diagnostic scopes, creates targets and custom commands, tracks configure-time side effects, and bridges configure-time semantics into generation-time actions.

## Important APIs/Data Structures
- Construction/state:
  - `cmMakefile::cmMakefile(...)`: initializes policy and diagnostic scopes, source groups, loop barriers, and regex helpers.
  - `cmStateSnapshot`: primary mutable state carrier for directory, variable, policy, and diagnostic scope.
  - `cmDirectoryId`: opaque per-instance identifier.
- Parsing/execution:
  - `Configure()`, `ConfigureSubDirectory(...)`
  - `ReadListFile(...)`, `ReadDependentFile(...)`, `ReadListFileAsString(...)`
  - `RunListFile(...)`
  - `ExecuteCommand(...)`
  - `ExpandArguments(...)`, `ExpandVariablesInString(...)`
- RAII helpers that enforce scope correctness:
  - `CallRAII` / `CallScope`
  - `IncludeScope`
  - `ListFileScope`
  - `BuildsystemFileScope`
  - `DeferScope` / `DeferCallScope`
  - `PolicyPushPop`, `DiagnosticPushPop`, `VariablePushPop`
  - `FunctionPushPop`, `MacroPushPop`
  - `FindPackageStackRAII`
- Build graph mutation:
  - `AddSubDirectory(...)`
  - `AddExecutable(...)`, `AddLibrary(...)`, `CreateNewTarget(...)`, `AddImportedTarget(...)`
  - `AddCustomCommandToTarget(...)`, `AddCustomCommandToOutput(...)`, `AppendCustomCommandToOutput(...)`
  - `AddGeneratorAction(...)`, `Generate(...)`, `GenerateAfterGeneratorTargets(...)`
- Safety and diagnostics:
  - `IssueMessage(...)`, `IssueDiagnostic(...)`, `IssuePolicyWarning(...)`
  - `CanIWriteThisFile(...)`
  - `GetRecursionDepthLimit()`
  - `EnforceDirectoryLevelRules()`

## Control Flow
The top-level directory entry is `Configure()`. It computes the current `CMakeLists.txt` path, seeds the persistent backtrace root, enters `BuildsystemFileScope`, ensures `CMakeFiles/` exists, parses the top-level listfile, applies root-only checks such as implicit `project()` insertion and `cmake_minimum_required()`/`CMP0000` handling, then executes the parsed functions through `RunListFile(...)`. Deferred commands are accumulated in a `DeferCommands` object and executed after the main command stream. Finally, queued subdirectories are configured and user-provided dependency files are added.

`RunListFile(...)` is the sequential interpreter loop. It appends the listfile to dependency tracking, executes each parsed `cmListFileFunction` via `ExecuteCommand(...)`, stops on fatal errors or script exit, and handles `return()` by raising requested variables to the parent scope. If deferred calls were recorded, it replays them afterward with dedicated defer scopes and backtrace markers.

`ExecuteCommand(...)` is the single-command dispatch path. It first checks whether a function blocker intercepts the command, then pushes call-stack state with `CallScope`, enforces recursion limits, resolves the command implementation by exact name from `cmState`, optionally emits trace output, invokes the command, and translates failure/nested-error state into fatal diagnostics. A post-execution callback hook can be triggered after each dispatch.

On the build-graph side, custom commands are not always materialized immediately. `AddCustomCommandToTarget(...)`, `AddCustomCommandToOutput(...)`, and related helpers validate commands, create generated output source placeholders, snapshot policy values, and enqueue generator actions. Later `DoGenerate()`/`GenerateAfterGeneratorTargets()` runs those deferred actions against a `cmLocalGenerator`, which is how configure-time declarations become generator-time rules.

The file also implements scope transitions for functions and macros. Function scope creates a variable scope plus loop and file-lock barriers; macro scope intentionally does not create a new variable scope, preserving macro textual semantics while still pushing policy, diagnostic, and function-blocker boundaries.

## Dependencies
- Parsing and language model:
  - `cmListFileCache`, `cmListFileFunction`, `cmListFileArgument`
  - `cmExecutionStatus`
  - `cmFunctionBlocker`
  - `cmState`, `cmStateSnapshot`, `cmStateDirectory`, `cmStateTypes`
- Build graph and generation:
  - `cmGlobalGenerator`, `cmLocalGenerator`
  - `cmTarget`, `cmSourceFile`, `cmCustomCommand`
  - `cmInstallGenerator`, `cmInstallSubdirectoryGenerator`
  - `cmTest`, `cmTestGenerator`
  - `cmGeneratorExpressionEvaluationFile`, `cmExportBuildFileGenerator`
- Diagnostics/instrumentation:
  - `cmPolicies`, `cmDiagnostics`, `cmMessenger`, `cmake`
  - optional `cmMakefileProfilingData`, `cmVariableWatch`, `cmDebuggerAdapter`
- Utility/runtime support:
  - `cmSystemTools`, `cmsys::RegularExpression`, filesystem/stream helpers, JSON support outside bootstrap builds.

## Integration Points
- `cmState` is the command registry and snapshot factory; nearly every scope transition flows through it.
- `cmake` receives final messages, trace output decisions, script exit codes, and current snapshot bookkeeping.
- `cmGlobalGenerator` indexes targets, owns makefiles, exposes file-lock pools, and mediates aliases.
- `cmLocalGenerator` is the consumer of queued `GeneratorAction`s during generation.
- Custom commands and target creation integrate configure-time DSL evaluation with later generator backends.
- Debugger/profiling hooks are wired into file parsing and function call boundaries without changing mainline semantics.

## Risks
- This file concentrates many cross-cutting responsibilities, so regressions can couple parsing, scope, diagnostics, and generation behavior unexpectedly.
- Scope correctness is subtle: unmatched policy/diagnostic pushes, deferred execution, macro versus function scope, and function blocker barriers all interact through nested snapshots.
- `ExecuteCommand(...)` relies on both return values and `cmExecutionStatus` flags; command authors must follow that contract precisely.
- `CanIWriteThisFile(...)` and directory-configuration rules enforce important safety guarantees, and mistakes here could allow unintended source-tree mutation.
- Root-directory fallback behavior such as implicit `project(Project)` and policy defaulting is intentionally opinionated; changes can alter long-standing compatibility behavior.

## Test/Build Signals
- Strong runtime assertions and fatal-error paths appear throughout: recursion depth, snapshot validity, blocker stack invariants, and unmatched push/pop detection.
- `#ifndef CMAKE_BOOTSTRAP` branches indicate separate bootstrap and full-featured builds; profiling, variable watching, JSON trace output, and source-group behavior differ across those modes.
- Trace/debug hooks (`GetTrace`, debug adapter callbacks, profiling RAII) are explicit observability surfaces for integration tests.
- High-value tests should cover listfile execution order, deferred call replay, scope raising on `return()`, subdirectory configuration, custom-command staging, and source-write restrictions.
