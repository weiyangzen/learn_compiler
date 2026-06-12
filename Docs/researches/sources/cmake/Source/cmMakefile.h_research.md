# Research: sources/cmake/Source/cmMakefile.h

## Purpose
`cmMakefile.h` declares the central per-directory CMake execution object. It defines the public and internal interface for parsing `CMakeLists.txt`, managing state scopes, creating targets/custom commands/tests, and transferring configure-time decisions into generator-time actions.

## Important APIs/Data Structures
- Core class: `cmMakefile`
- Identity/helper types:
  - `cmDirectoryId`
  - `GeneratorAction` and `GeneratorActionWhen`
  - `CommandSourceCallback`
  - `ImportedTargetScope`
  - `AppleSDK`
- High-level interpreter APIs:
  - `Configure()`, `ReadListFile(...)`, `ReadDependentFile(...)`, `ExecuteCommand(...)`
  - `ExpandArguments(...)`, `ExpandVariablesInString(...)`
  - `IssueMessage(...)`, `IssueDiagnostic(...)`
- Build graph APIs:
  - `AddExecutable(...)`, `AddLibrary(...)`, `AddSubDirectory(...)`
  - `AddCustomCommandToTarget(...)`, `AddCustomCommandToOutput(...)`
  - `AddGeneratorAction(...)`, `Generate(...)`, `GenerateAfterGeneratorTargets(...)`
- State/property APIs:
  - variable definitions, cache definitions, properties, include/link/compile settings, source groups, tests, install generators.
- Nested RAII helpers:
  - `PolicyPushPop`, `DiagnosticPushPop`, `VariablePushPop`
  - `FunctionPushPop`, `MacroPushPop`, `ScopePushPop`
  - `SetGlobalTargetImportScope`
  - `FindPackageStackRAII`, `DebugFindPkgRAII`, `CallRAII`
- Internal deferred-execution structures:
  - `DeferCommand`
  - `DeferCommands`

## Control Flow
The header maps out the lifecycle of a directory configure pass. A makefile is constructed with a `cmGlobalGenerator` and `cmStateSnapshot`, then callers drive it through `Configure()` or lower-level listfile readers. Parsed commands are executed through `ExecuteCommand(...)`, which is observable via `OnExecuteCommand(...)`. Graph mutations may happen immediately or be queued as `GeneratorAction`s to run later during `Generate(...)` / `GenerateAfterGeneratorTargets(...)`.

The many nested helper classes show that scope transitions are fundamental to this type. Function, macro, variable, policy, and diagnostic scopes are all explicitly pushed/popped rather than being incidental implementation details. The header also shows that deferred execution, imported-target scoping, and find-package stack tracking are first-class concepts in the object model.

## Dependencies
- Heavy dependence on CMake core types: `cmStateSnapshot`, `cmPolicies`, `cmDiagnostics`, `cmTarget`, `cmCustomCommand`, `cmListFileCache`, `cmFindPackageStack`, `cmValue`.
- Standard library containers and functional types for large mutable state surfaces.
- Optional non-bootstrap dependency on `cmSourceGroup`.
- Forward declarations keep compile coupling manageable despite the class breadth.

## Integration Points
- `cmMakefile` sits between parser/runtime code and generator/back-end code.
- It exposes enough API for commands to mutate directory state, build targets, install rules, tests, variables, and custom commands.
- The declaration of `GeneratorAction` explicitly ties configure-time code to `cmLocalGenerator`.
- `GetState()`, `GetGlobalGenerator()`, and `GetCMakeInstance()` expose the object's central placement in the CMake runtime graph.

## Risks
- The interface surface is very large, making accidental coupling easy and selective reasoning difficult.
- Many public methods expose mutable global-ish behavior on a per-directory object, so ordering bugs are a structural risk.
- The presence of many friend/helper classes and internal scope types indicates invariants that are easy to violate if future changes bypass the intended RAII helpers.
- Header size and breadth also make compile-time dependency management fragile.

## Test/Build Signals
- The header advertises major test seams: `OnExecuteCommand`, deferred command structures, scope push/pop helpers, and generator-action staging.
- `#if !defined(CMAKE_BOOTSTRAP)` is a clear build split that affects available features.
- Because this file is the declaration nexus, API drift between header and implementation would be high-impact and quickly visible at compile time.
