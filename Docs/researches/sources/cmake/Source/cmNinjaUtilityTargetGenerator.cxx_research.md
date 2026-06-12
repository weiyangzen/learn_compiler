# Research: sources/cmake/Source/cmNinjaUtilityTargetGenerator.cxx

## Purpose

`cmNinjaUtilityTargetGenerator.cxx` implements Ninja emission for non-linking targets such as utility targets and global targets. Its job is to turn pre-build/post-build custom commands and source-attached custom commands into a single utility command edge plus the phony target aliases that other targets depend on, while still honoring per-config behavior, byproducts, cleaning, and target dependencies.

## Important APIs and Data Structures

The file implements `cmNinjaUtilityTargetGenerator`, whose main logic is concentrated in `Generate` and `WriteUtilBuildStatements`. It uses:

- `cmNinjaBuild` for the phony target edge
- `cmGlobalNinjaGenerator::CCOutputs` to capture the synthetic `.util` output and custom-command byproducts
- `cmCustomCommandGenerator` to materialize command lines, dependencies, byproducts, comments, and terminal usage
- inherited helpers such as `MapToNinjaPath`, `AdditionalCleanFiles`, and `AppendTargetDepends`

The synthetic utility command output path, `<binary>/CMakeFiles[/<config>]/<target>.util`, is the important artifact used to represent "this utility work ran" in the Ninja graph.

## Control Flow

`Generate(config)` decides whether to emit one utility edge or per-file-config edges. Non-per-config targets emit once. Per-config targets iterate over available file configurations, but global targets skip cross-config duplicates.

`WriteUtilBuildStatements(config, fileConfig)` performs the actual work:

1. compute the synthetic `.util` output path
2. gather pre-build and post-build custom commands, accumulating command lines, dependencies, comments, byproducts, and `uses_terminal`
3. gather source-file custom commands and add their outputs/byproducts as dependencies
4. compute phony outputs for the target and append target/artifact dependencies
5. if no commands exist, write a phony target that depends directly on the gathered deps
6. otherwise, write a custom-command build edge for the `.util` output and make the phony target depend on that synthetic output
7. register additional clean files and add the logical target alias when appropriate

The command path includes legacy variable substitution for `$(CMAKE_SOURCE_DIR)`, `$(CMAKE_BINARY_DIR)`, and `$(ARGS)` before it is expanded for configuration-specific directories.

## Dependencies

The implementation depends on `cmGeneratorTarget` and `cmTarget` for target kind/per-config behavior, `cmLocalNinjaGenerator` and `cmGlobalNinjaGenerator` for build-edge emission, and `cmCustomCommandGenerator` for command realization. It also relies on generator-expression parsing to compute command comments.

## Integration Points

This file is the bridge between utility/global targets in the CMake model and actual Ninja edges. Other targets can depend on the phony output set it writes. The global generator consumes the byproducts for clean-target construction, and source-level custom commands become part of the target's dependency closure through this path.

## Risks

The biggest risk is configuration duplication or omission. Utility targets may be emitted once, once per config, or once per file-config pair depending on `IsPerConfig`, cross-config support, and target type. Another subtle area is the synthetic `.util` artifact: if callers forget that the phony target may depend on this marker instead of the raw commands, dependency reasoning gets confusing. The hard-coded legacy string replacements also suggest compatibility behavior that could surprise users with unusual custom command content.

## Test/Build Signals

Useful signals include correct generation of `.util` outputs when commands exist, absence of those outputs when a pure phony dependency target is sufficient, correct propagation of `uses_terminal`, byproduct cleaning, and logical target aliases for non-global targets. Multi-config tests and source-attached custom-command tests are the best checks because most of the complexity in this file is about configuration scoping and dependency aggregation rather than command formatting.
