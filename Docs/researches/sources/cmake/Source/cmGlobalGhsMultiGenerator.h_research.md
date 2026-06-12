# Research: sources/cmake/Source/cmGlobalGhsMultiGenerator.h

## Purpose
`cmGlobalGhsMultiGenerator.h` declares the Green Hills MULTI specialization of `cmGlobalGenerator`. It defines the public generator identity/capabilities, the overrides needed for Green Hills toolset/platform handling, and the private helpers used to emit top-level and per-target `.gpj` build files.

## Important APIs/Data Structures
- Public API exposes `GetActualName`, `GetName`, `GetDocumentation`, `SupportsToolset`, `SupportsPlatform`, `SetGeneratorToolset`, `SetGeneratorPlatform`, `EnableLanguage`, `FindMakeProgram`, `ComputeTargetObjectDirectory`, and `WriteFileHeader`.
- Generation-specific overrides are `Generate`, `GenerateBuildCommand`, and `AddExtraIDETargets`.
- Private output helpers organize emitted Green Hills artifacts: `OutputTopLevelProject`, `WriteTopLevelProject`, `WriteMacros`, `WriteHighLevelDirectives`, `WriteSubProjects`, `WriteTargets`, `WriteProjectLine`, `WriteCustomRuleBOD`, and `WriteCustomTargetBOD`.
- Ordering helpers `ComputeTargetBuildOrder`, `VisitTarget`, `TargetCompare`, and nested `OrderedTargetDependSet` define a deterministic target traversal separate from the base class ordering.
- State fields `StampFile` and `ProjectTargets` hold regeneration-target output and the current sorted target set for a project root.

## Control Flow
- The declared overrides show that this generator inserts Green Hills behavior at three key phases:
  - configuration-time toolset/platform negotiation;
  - generation-time project/BOD file emission;
  - build-command generation for `gbuild`.
- Target ordering is intentionally specialized: the base class provides the direct dependency graph, while this header declares a secondary ordered multiset and DFS helpers to linearize per-target `.gpj` inclusion order.
- Extra IDE targets are part of the generator contract, not an afterthought, which explains why predefined targets like `ALL_BUILD` and `RERUN_CMAKE` are handled here instead of in local generators.

## Dependencies
- Inherits directly from `cmGlobalGenerator` and reuses `cmGlobalGeneratorFactory` through `NewFactory()`.
- Declares dependencies on `cmGeneratorTarget`, `cmLocalGenerator`, `cmMakefile`, and `cmTargetDepend`, reflecting that both project emission and ordering logic work with generator-target level concepts.

## Integration Points
- `NewFactory()` makes this class discoverable to the global generator registry.
- `CreateLocalGenerator` binds it to the Green Hills local generator implementation.
- The nested ordering types integrate with `cmGlobalGenerator::TargetDependSet`, so this generator remains aligned with the global dependency graph computed by the base pipeline.

## Risks
- The class surface is broad for a specialized generator: file emission, tool discovery, platform synthesis, and custom dependency ordering all live here, so regressions can cut across configure, generate, and build paths together.
- `SupportsToolset()` and `SupportsPlatform()` return `true`, which means front-end argument parsing will permit `-T` and `-A`; any gaps in the corresponding override implementations become user-visible configuration failures.
- The private target-order helpers imply custom graph traversal logic that must stay consistent with the base dependency model to avoid missing or duplicated project references.

## Test/Build Signals
- Static metadata and capability methods are directly testable through generator enumeration and help text.
- The declaration of dedicated file-writing helpers implies expected Green Hills artifacts: top-level project files, per-target project files, and BOD customization files.
- Presence of regeneration-target helpers and build-command overrides indicates tests should cover `cmake --build`, `clean`, and rerun-CMake integration specifically for the Green Hills generator.
