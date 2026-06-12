# Research: sources/cmake/Source/cmLocalUnixMakefileGenerator3.h

## Purpose
This header defines the public and protected surface of the local Unix Makefiles generator. It exposes the directory-level generation, dependency maintenance, command emission, and helper-rule APIs used by the rest of the Unix make backend.

## Important APIs/Data Structures
- `Generate()`, `ComputeHomeRelativeOutputPath()`, and `GetObjectOutputRoot(...)` define the top-level directory generation contract.
- `WriteMakeRule(...)`, `WriteMakeVariables(...)`, `WriteSpecialTargetsTop/Bottom(...)`, and `CreateCDCommand(...)` are the core rule-authoring helpers.
- `UpdateDependencies(...)` and `ClearDependencies(...)` expose the command-line hooks used by generated makefiles to maintain dependency state.
- `GetImplicitDepends(...)` and `AddImplicitDepends(...)` surface the per-target, per-language dependency-map cache.
- `EchoColor`, `EchoProgress`, `ImplicitDepend*` maps, `LocalObjectEntry`, `LocalObjectInfo`, `MakeVariableMap`, `ShortMakeVariableMap`, and `CommandsVisited` are the primary data structures shaping output and dependency behavior.

## Control Flow
- The declaration layout shows the generator splits work into file emission (`WriteLocalMakefile`, `WriteDirectoryInformationFile`, `WriteDependLanguageInfo`), command assembly (`AppendCustomCommand*`, `AppendCleanCommand`, `AppendEcho`), and dependency scanning (`ScanDependencies`, `CheckMultipleOutputs`).
- Protected helpers indicate that target-specific generators collaborate with this class rather than bypassing it, especially for custom commands and clean scripts.
- Friend declarations for `cmMakefile*TargetGenerator` classes and `cmGlobalUnixMakefileGenerator3` confirm that this class is a central coordination point in the Unix make backend.

## Dependencies
- Inherits from `cmLocalCommonGenerator`.
- Depends on `cmDepends::DependencyMap` and `cmDependencyScannerKind` for implicit dependency tracking.
- Uses `cmCustomCommand`, `cmCustomCommandGenerator`, `cmGeneratorTarget`, `cmSourceFile`, and `cmMakefile`.

## Integration Points
- Supplies services to concrete makefile target generators through friendship and protected helpers.
- Bridges directory-level metadata to the global Unix make generator through recursive make invocations, target directories, and help-target aggregation.
- Exposes object-target enumeration for tooling integrations, explicitly noted as being used by the Eclipse generator.

## Risks
- The header advertises a large mutable state surface, especially around dependency caches and visited-command tracking; lifetime and invalidation rules matter.
- Friend-heavy design means internal changes can have broad downstream effects in target generators.
- Generator-specific toggles such as Watcom/Borland handling and make-variable length constraints are part of the API surface and easy to break accidentally.

## Test/Build Signals
- Public dependency-update hooks indicate this class participates directly in generated build-time commands and should be exercised by end-to-end make invocations.
- `GetIndividualFileTargets` and object-output APIs suggest snapshot-style tests can validate emitted helper target names.
- The presence of options for color, preprocessed rules, and assembly rules signals multiple build-matrix dimensions for generator tests.
