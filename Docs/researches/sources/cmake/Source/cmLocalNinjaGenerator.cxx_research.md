# Research: sources/cmake/Source/cmLocalNinjaGenerator.cxx

## Purpose
This implementation is the Ninja-local generator backend for a single CMake directory. Its main job is to translate directory-level targets, custom commands, pools, and cleanup metadata into the per-directory Ninja fragments consumed by the global Ninja generator.

## Important APIs/Data Structures
- `cmLocalNinjaGenerator::Generate()` is the entry point. It computes `HomeRelativeOutputPath`, emits processed-makefile markers, writes top-level Ninja headers for the root directory, delegates target generation to `cmNinjaTargetGenerator`, and finally emits custom-command build statements plus additional clean files per configuration.
- `BuildCommandLine`, `WriteCommandScript`, and `AppendCustomCommandLines` are the command-materialization path. They decide whether a custom command stays inline in `build.ninja` or spills into a generated shell/batch script when command length approaches OS limits.
- `WriteCustomCommandBuildStatement` converts a `cmCustomCommand` plus the set of consuming `cmGeneratorTarget`s into a Ninja `build` edge, including explicit outputs, byproducts, depfiles, order-only dependencies, job pools, `uses_terminal`, and `restat` behavior.
- `CustomCommandTargets` and `CustomCommands` are the local bookkeeping structures that remember which custom commands were attached to which targets before final emission.
- Helper writers such as `WriteBuildFileTop`, `WriteNinjaRequiredVersion`, `WritePools`, `WriteNinjaFilesInclusionConfig/Common`, and `WriteNinjaWorkDir` emit the directory-scoped metadata that the global Ninja layer expects.

## Control Flow
- Generation starts by choosing the object-output root and computing a top-binary-relative path for use in Ninja paths.
- The generator writes processed-source annotations to the common stream and, in multi-config mode, to each config-specific implementation stream.
- Root directories additionally emit the high-level Ninja prologue: project header, required Ninja version, config variable, rules/common-file includes, workdir variable, and named job pools.
- Each in-build-system target is handed to `cmNinjaTargetGenerator::New(...)`; per-config targets are expanded across configs, with extra phony aliases for global targets in multi-config mode.
- After target rules exist, the generator revisits all remembered custom commands and emits them configuration by configuration. It intersects target dependency closures when a custom command belongs to multiple targets to avoid overspecified cycles.
- Large custom command sequences are serialized into scripts and referenced by hash-stabilized command lines so Ninja notices script-content changes.

## Dependencies
- Depends heavily on `cmGlobalNinjaGenerator` for stream ownership, path encoding, target output/dependency expansion, pool support checks, and final `build` emission.
- Uses `cmNinjaTargetGenerator` to emit target-specific rules instead of implementing compile/link edges directly here.
- Uses `cmCustomCommandGenerator`, `cmGeneratorExpression`, and CMake policy handling (`CMP0116`, `CMP0212`) to resolve config-specific outputs, depfiles, and dependencies.
- Uses `cmGeneratedFileStream`, `cmSystemTools`, and `cmCryptoHash` for script writing, filesystem creation, and content/path hashing.

## Integration Points
- Integrates upward with the global Ninja generator through config/common/rules streams and global target alias emission.
- Integrates sideways with `cmGeneratorTarget` and `cmSourceFile` metadata when deciding symbolic outputs, support directories, utility outputs, and per-config target artifacts.
- Integrates with user-facing CMake properties such as `JOB_POOLS`, `CMAKE_JOB_POOLS`, `RULE_LAUNCH_CUSTOM`, `ADDITIONAL_CLEAN_FILES`, and `CMAKE_CL_SHOWINCLUDES_PREFIX`.

## Risks
- Custom-command deduplication and dependency-closure intersection are correctness-sensitive; unusual indirect dependency graphs can still defeat the heuristic, which the file itself notes.
- Cross-config custom commands in Ninja Multi-Config rely on generator-expression-based unique outputs/byproducts. Non-unique expansions silently fall back to less capable behavior.
- Script spilling depends on command-length estimation and path hashing; any mismatch between inline and script execution semantics can create platform-specific regressions.
- Policy-gated depfile rewriting (`CMP0116`) and target-dependency resolution (`CMP0212`) mean behavior shifts across policy states are a likely compatibility surface.

## Test/Build Signals
- Emits `ninja_required_version` based on actual features used, which is a direct build-signal guard against unsupported Ninja versions.
- Writes depfiles (`link.d`, custom-command depfiles) and `restat` metadata, indicating strong coupling to incremental rebuild correctness.
- Uses `copy-if-different` style generated streams indirectly via global stream management and hashes generated scripts into command lines so build graph changes are observable.
- Supports `ADDITIONAL_CLEAN_FILES` and per-config utility outputs, which are useful signals for generator integration tests covering clean, multi-config, and custom-command rebuild behavior.
