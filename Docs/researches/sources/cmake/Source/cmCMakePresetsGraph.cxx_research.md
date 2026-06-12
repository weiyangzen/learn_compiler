# Research: sources/cmake/Source/cmCMakePresetsGraph.cxx

## Purpose
This file implements the core presets graph lifecycle after raw JSON parsing: inheritance validation, macro expansion, condition evaluation, workflow reachability checks, configure-environment propagation, and preset list printing.

## Important APIs/data structures
- Inheritance helpers: `InheritString`, `InheritOptionalValue`, `InheritVector`, `InheritMap`.
- Graph traversal: `VisitPreset(...)` and `ComputePresetInheritance(...)`.
- Macro support: `EnvironmentMacroExpander`, `VisitEnv(...)`, `CheckExpandMacros(...)` overloads, `ExpandMacros(graph, preset, out)`, `ExpandImmediateMacros<T>(...)`.
- Condition evaluation implementations for `EqualsCondition`, `InListCondition`, `MatchesCondition`, `AnyAllOfCondition`, and `NotCondition`.
- Workflow helpers: `SetupWorkflowConfigurePreset(...)`, `TryReachPresetFromWorkflow(...)`.
- Public graph operations: `ReadProjectPresets`, `ReadProjectPresetsInternal`, `GetGeneratorForPreset`, preset list printers, and `ClearPresets`.

## Control flow
- `ReadProjectPresets(...)` normalizes `SourceDir`, clears prior state, and delegates to `ReadProjectPresetsInternal(...)`.
- `ReadProjectPresetsInternal(...)` loads root/user preset files, then runs:
1. inheritance computation for every preset category,
2. configure/build/test/package environment grafting from referenced configure presets,
3. macro expansion and condition evaluation into `PresetPair<T>::Expanded`,
4. workflow step validation, including first-step and reachability rules.
- `VisitPreset(...)` performs DFS-style inheritance checks with cycle detection and calls each preset's pre-/during-/post-inherit hooks.
- Expansion treats undefined vendor macros as ignorable but treats unknown non-vendor macros or environment cycles as errors.
- Printing filters out hidden presets, presets whose expansion failed, and presets whose conditions evaluated false.

## Dependencies
- `cmCMakePresetsErrors` for all semantic failures.
- `cmCMakePresetsGraphInternal` for macro and condition interfaces.
- `cmSystemTools`, `cmStringAlgorithms`, and `cmsys::RegularExpression` for filesystem/path behavior and regex conditions.
- Standard I/O is used directly for list printing.

## Integration points
- This file sits between the raw JSON readers and any higher-level consumer that resolves or lists presets.
- It depends on `OriginFile->ReachableFiles` populated by JSON include processing for safe inheritance and workflow references.
- `GetGeneratorForPreset(...)` lets other expansion logic derive generator context from non-configure presets.

## Risks
- Inheritance ordering and DFS cycle tracking are correctness-critical; regressions here can silently corrupt merged preset state.
- Environment macro expansion is recursive and cycle-sensitive, which is an obvious source of subtle disabled/error behavior.
- Configure environment inheritance for build/test/package presets mutates the unexpanded preset before macro expansion; that ordering is intentional and easy to break.
- Workflow validation is strict about a single configure root and file reachability, so include-graph mistakes surface late in the read pipeline.

## Test/build signals
- The file has many explicit template instantiations and overloads, so compile coverage is strong.
- Behavioral tests should cover cyclic inheritance, condition disabling, environment recursion, workflow step validation, and list-print filtering; these are the major runtime signals visible from this implementation.
