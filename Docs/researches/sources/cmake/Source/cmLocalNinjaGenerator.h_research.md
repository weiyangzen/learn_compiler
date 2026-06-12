# Research: sources/cmake/Source/cmLocalNinjaGenerator.h

## Purpose
This header declares the directory-scoped Ninja generator interface. It defines how a local generator participates in target emission, custom-command lowering, per-config stream selection, and Ninja-specific path handling.

## Important APIs/Data Structures
- `Generate()` is the main override that drives file emission for the directory.
- `CreateRulePlaceholderExpander(...)` customizes placeholder expansion for Ninja, notably wiring in `$TARGET_IMPLIB`.
- `BuildCommandLine(...)`, `AppendCustomCommandLines(...)`, and `AppendCustomCommandDeps(...)` expose the public/custom-command shaping API used by target generators.
- `AppendTargetOutputs(...)` and `AppendTargetDepends(...)` are forwarding helpers that let collaborators obtain Ninja artifact/dependency lists through the local generator.
- `CreateUtilityOutput(...)` and `MakeCustomCommandGenerators(...)` define the multi-config custom-command surface.
- `CustomCommandTargetMap`, `CustomCommandTargets`, and `CustomCommands` store the directory-level registration of custom commands before final emission.

## Control Flow
- The declared API suggests a two-phase generation model: targets/custom commands register through helper calls, then private writers emit build-file headers, include statements, pools, workdir state, and custom-command build edges.
- The split among `GetImplFileStream`, `GetCommonFileStream`, and `GetRulesFileStream` shows the generator writes to multiple Ninja fragments rather than a single monolithic file.
- Private methods like `WriteBuildFileTop`, `WriteCustomCommandBuildStatement`, `WriteCommandScript`, and `AdditionalCleanFiles` indicate that top-level metadata, command lowering, and cleanup registration are all explicit postprocessing stages.

## Dependencies
- Inherits from `cmLocalCommonGenerator`, so it reuses shared local-generator services for path conversion, placeholder expansion, and custom-command support.
- Depends on Ninja-specific types such as `cmNinjaDeps` and `cmNinjaTargetDepends`, plus global services from `cmGlobalNinjaGenerator`.
- Exposes interactions with `cmCustomCommand`, `cmCustomCommandGenerator`, `cmGeneratorTarget`, `cmGeneratedFileStream`, and `cmListFileBacktrace`.

## Integration Points
- Serves as the per-directory companion to `cmGlobalNinjaGenerator`.
- Acts as a service object for target generators that need command lines, output roots, dependency files, and working-directory-relative paths.
- Bridges local CMake metadata to Ninja through utility outputs, byproducts, and additional clean-file registration.

## Risks
- The header exposes a broad custom-command API surface; behavior changes here propagate into all Ninja target generators.
- Multiple output streams and config-specific file streams create ordering and consistency risk if callers assume a single output location.
- The stored `CustomCommandTargets` map means lifecycle/order assumptions matter; duplicate or late registration bugs would affect final emission.

## Test/Build Signals
- Presence of explicit depfile, utility-output, and additional-clean-file APIs signals that incremental-build and clean-target tests should exercise this class.
- `GetObjectOutputRoot` and `GetLinkDependencyFile` indicate build-layout stability is part of the contract and suitable for generator-output snapshot tests.
- Config-aware stream methods and `MakeCustomCommandGenerators` imply multi-config Ninja tests are especially relevant.
