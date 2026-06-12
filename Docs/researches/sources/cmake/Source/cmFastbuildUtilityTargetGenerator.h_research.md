# Research: sources/cmake/Source/cmFastbuildUtilityTargetGenerator.h

## Purpose
`cmFastbuildUtilityTargetGenerator.h` declares the lightweight FASTBuild generator subclass responsible for utility-style targets. It exists primarily to override `Generate()` with alias/custom-command-oriented behavior rather than object/linker emission.

## Important APIs/data structures
- `class cmFastbuildUtilityTargetGenerator : public cmFastbuildTargetGenerator`.
- Constructor `cmFastbuildUtilityTargetGenerator(cmGeneratorTarget*, std::string)`.
- `void Generate() override`.

## Control flow
1. Instances are created through the shared FASTBuild target-generator factory for utility/global/interface target types.
2. Callers invoke `Generate()`, which in the implementation builds a `FastbuildAliasNode`, attaches utility dependencies and custom-command exec nodes, then registers the result.

## Dependencies
- Inherits from `cmFastbuildTargetGenerator`.
- Forward-declares `cmGeneratorTarget`.
- Pulls in the base header and standard string support only; almost all behavior is delegated to the `.cxx` file and base class.

## Integration points
- Serves as the type boundary separating utility-target handling from normal compiled-target handling.
- Shares all common helper infrastructure from the FASTBuild base class.

## Risks
- The header is intentionally minimal, so consumers must know the semantic difference from the normal generator via factory selection rather than type-specific public APIs.
- Because it exposes only `Generate()`, any future specialized utility-target customization likely expands private implementation complexity rather than the type surface.

## Test/build signals
- No executable logic lives here, but the overridden `Generate()` maps to implementation behavior covered by `ExternalProjectSubdir`, `RunCMake.CPack*`, and custom-command ordering tests cited in the `.cxx` file.
