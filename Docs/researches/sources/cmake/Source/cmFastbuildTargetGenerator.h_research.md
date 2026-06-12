# Research: sources/cmake/Source/cmFastbuildTargetGenerator.h

## Purpose
`cmFastbuildTargetGenerator.h` declares the common base class for FASTBuild target emission in CMake. It defines the shared API that concrete generators use to translate `cmGeneratorTarget` state into FASTBuild nodes, centralizes helper hooks for custom commands, include flags, dependency tracking, path conversion, macOS bundle content, and cleanup registration, and exposes the factory used to choose the correct concrete generator per target type.

## Important APIs/data structures
- `enum class FastbuildBuildStep`: phase model for custom-command generation.
- `class cmFastbuildTargetGenerator : public cmCommonTargetGenerator`: shared base for all FASTBuild target generators.
- `static cmFastbuildTargetGenerator* New(cmGeneratorTarget*, std::string)`: abstracted subtype factory.
- `virtual void Generate()`: concrete generation entry point overridden by subclasses.
- `GetClangTidyReplacementsFilePath`, `AddIncludeFlags`: overrides from `cmCommonTargetGenerator` that align analysis/compile flag behavior with FASTBuild layouts.
- Protected helpers such as `GenerateCommands`, `GetAppleTextStubCommand`, `GetDepsCheckExec`, `AddOutput`, `GetDepends`, `MakeCustomLauncher`, `GetCustomCommandTargetName`, and script-writing utilities.
- `MacOSXContentGeneratorType`: nested callback adapter used by `cmOSXBundleGenerator`.
- State members:
  `MacOSXContentGenerator`, `OSXBundleGenerator`, `MacContentFolders`, `CopyNodes`, `LocalGenerator`, `TargetDirectDependencies`, `Config`, `OutputsToReplace`, and `OutputToExecName`.

## Control flow
1. Consumers call `New` with a `cmGeneratorTarget` and config to obtain the correct subclass instance.
2. Concrete subclasses call protected helpers from their own `Generate()` implementation:
   custom-command phases are converted with `GenerateCommands`, script files are emitted through `WriteScriptProlog`/`WriteCmdsToFile`/`WriteScriptEpilog`, and dependency/output bookkeeping is populated through `AddOutput`, `GetDepends`, and `AddExecArguments`.
3. macOS bundle/resource generation passes through `MacOSXContentGeneratorType`, which stores copy-node side effects back on the owning generator.
4. Once target nodes are assembled, subclasses can add target-level dependencies with `AddObjectDependencies`, `AddLinkerNodeDependencies`, and cleanup metadata via `AdditionalCleanFiles`.

## Dependencies
- Inherits from `cmCommonTargetGenerator`.
- Depends on generator/model types: `cmGeneratorTarget`, `cmLocalFastbuildGenerator`, `cmMakefile`, `cmGlobalFastbuildGenerator`, `cmGlobalGenerator`.
- Depends on FASTBuild node definitions transitively through included FASTBuild generator headers.
- Uses `cmsys::ofstream` for script output and `cmOSXBundleGenerator` for Apple bundle integration.

## Integration points
- Subclassed by `cmFastbuildNormalTargetGenerator` and `cmFastbuildUtilityTargetGenerator`.
- Bridges between generic CMake target generation and FASTBuild-specific global/local generator implementations.
- Provides IDE-project and clean-file support indirectly through the global FASTBuild generator accessed by subclasses.
- Acts as the location where custom-command semantics are normalized before becoming FASTBuild graph nodes.

## Risks
- The base class exposes a large protected surface, so subtle contract assumptions between this class and its subclasses are not enforced by the type system.
- Output-remapping state lives on the generator instance; helper call ordering matters.
- `Generate()` is a no-op in the base type, so callers must rely on the factory or concrete types rather than the base alone.

## Test/build signals
- The header itself has no executable logic, but its declared helpers correspond to behavior covered by the `.cxx` implementation’s inline test references around custom commands, bundle handling, output tracking, and cleanup.
- The inclusion of `cmGlobalFastbuildGenerator.h` and `cmOSXBundleGenerator.h` signals this base class is a central integration seam for both graph generation and Apple bundle packaging.
