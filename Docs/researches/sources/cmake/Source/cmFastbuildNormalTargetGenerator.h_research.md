# Research: sources/cmake/Source/cmFastbuildNormalTargetGenerator.h

## Purpose
`cmFastbuildNormalTargetGenerator.h` declares the concrete FASTBuild target generator used for non-utility targets. It specializes the shared FASTBuild base with APIs for compile-rule derivation, source/object emission, unity build support, CUDA device linking, link dependency resolution, resource copying, module-definition generation, and final target assembly.

## Important APIs/data structures
- `class cmFastbuildNormalTargetGenerator : public cmFastbuildTargetGenerator`.
- Persistent state:
  `RulePlaceholderExpander`, `ObjectOutDir`, `Languages`, `CompileObjectCmakeRules`, `CudaCompileMode`, `UsingCommandLine`, `TargetIncludesByLanguage`, and `CompileFlagsByLangAndArch`.
- Public API:
  constructor and `void Generate() override`.
- Private compile/object methods:
  `GetLanguages`, `GetCompileObjectCommand`, `GetCudaCompileMode`, `ComputeCodeCheckOptions`, `ComputeRuleVariables`, `GetCompileOptions`, `GetArches`, `ComputeCompilerAndOptions`, `ComputeDefines`, `ComputePCH`, `DetectCompilerFlags`.
- Private link/finalization methods:
  `GenerateLink`, `DetectBaseLinkerCommand`, `GetLinkCommand`, `GetLinkerExecutableAndArgs`, `ApplyLinkRuleLauncher`, `ApplyLWYUToLinkerCommand`, `GenerateCudaDeviceLink`, `Append*` dependency helpers, `ProcessManifests`, `AddStampExeIfApplicable`, `ProcessPostBuildForStaticLib`, `AddLipoCommand`, `GenerateModuleDefinitionInfo`, `GetSymlinkExecs`, `AddPrebuildDeps`.
- Unity helpers:
  `GetUnityBatchSize`, `GenerateUnity`, `GenerateGroupedUnityNode`, `GetOneUnity`.

## Control flow
1. A caller constructs the generator for a `cmGeneratorTarget` and configuration.
2. `Generate()` orchestrates the full target pipeline using the declared helper families:
   path setup, launcher setup, command-phase generation, object emission, optional CUDA device-link emission, final linker-node generation, alias/post-build shaping, and global registration.
3. Compile path helpers derive per-source flags and object-list settings.
4. Link path helpers resolve target and artifact dependencies into FASTBuild-compatible forms.
5. Unity and PCH helpers adjust source grouping before final node emission.

## Dependencies
- Inherits shared FASTBuild behavior from `cmFastbuildTargetGenerator`.
- Uses `cmComputeLinkInformation`, `cmGeneratorTarget`, `cmGlobalFastbuildGenerator`, and `cmRulePlaceholderExpander`.
- Forward-declares `cmSourceFile` and relies on the FASTBuild node types included transitively via the base header.

## Integration points
- Instantiated by `cmFastbuildTargetGenerator::New` for executable/library/object targets.
- Consumes target metadata from `cmGeneratorTarget` and exposes no new public protocol beyond overriding `Generate()`.
- Couples compile and link generation with FASTBuild graph types defined elsewhere in the FASTBuild generator stack.

## Risks
- The header advertises a very large private helper surface, reflecting a high-complexity implementation with many internal invariants.
- `UsingCommandLine` is mutable state that influences how later link dependencies are represented, so helper ordering is significant.
- Cross-cutting concerns like unity, PCH, CUDA, and Apple bundles share one class rather than separate strategy objects.

## Test/build signals
- While the header has no logic itself, its API mirrors the implementation areas that carry extensive inline references to `RunCMake` and feature-specific tests.
- The presence of dedicated helpers for code-check tools, CUDA device linking, symlink generation, and lipo indicates those behaviors are considered explicit build contracts, not incidental side effects.
