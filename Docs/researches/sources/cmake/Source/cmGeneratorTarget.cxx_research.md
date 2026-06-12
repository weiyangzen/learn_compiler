# Research: sources/cmake/Source/cmGeneratorTarget.cxx

## Purpose

`cmGeneratorTarget` is the generate-time façade around a logical `cmTarget`. This file implements the bulk of target realization logic that turns target properties, source lists, file sets, toolchain variables, policies, and generator capabilities into concrete build-facing answers: output names and directories, object file mappings, compile/link flags, import metadata, PDB paths, bundle/framework layouts, language standards, precompiled-header artifacts, module scanning behavior, and synthetic dependency targets for C++ module consumption.

The implementation is strongly cache-oriented. Many methods lazily compute per-configuration data and retain it in maps keyed by configuration, artifact type, language, or source file. The class also mediates between configure-time target state and generate-time consumers such as local/global generators, manifest creation, dependency tracing, link closure computation, and generated support-file creation.

## Important APIs And Data Structures

Key externally-relevant APIs implemented here include:

- `GetOutputName`, `GetFilePrefix`, `GetFileSuffix`, `GetFullName`, `GetFullPath`, `GetDirectory`, `GetOutputInfo`: derive final artifact naming and placement for runtime and import artifacts.
- `GetObjectSources`, `GetObjectName`, `ComputeObjectMapping`, `GetTargetObjectNames`, `GetTargetObjectLocations`: map sources to object outputs and expose install/build object locations.
- `GetClassifiedFlagsForSource`, `GetSourceVariables`, `AddExplicitLanguageFlags`, `AddCUDAArchitectureFlags`, `AddHIPArchitectureFlags`, `AddRustTargetFlags`, `AddSwiftTargetFlags`: assemble compile- and toolchain-facing flags.
- `GetCompileInfo`, `GetCompilePDBName`, `GetCompilePDBPath`, `GetPDBName`, `GetPDBDirectory`: compute debug symbol artifact naming and placement.
- `GetModuleDefinitionInfo`, `GetPchHeader`, `GetPchSource`, `GetPchFile`, `GetPchCreateCompileOptions`, `GetPchUseCompileOptions`: generate and reuse auxiliary build artifacts.
- `ComputeCompileFeatures`, `ApplyCXXStdTargets`, `CheckCxxModuleStatus`, `NeedDyndepForSource`, `DiscoverSyntheticTargets`: resolve language-standard/module behavior and synthesize helper targets.
- `GetImportInfo`, `ComputeImportInfo`, `GetImportedLibName`, `GetImportedXcFrameworkPath`: expose imported-target metadata.

Important internal structures visible in this file:

- `NameComponents`: cached `prefix`, `base`, `suffix` used to build final names.
- `OutputInfo`: cached per-config output directories for runtime/import/PDB artifacts.
- `CompileInfo`: cached per-config compile-PDB directory.
- `ModuleDefinitionInfo`: holds `.def` sources, whether a generated definition file is needed, and the generated path.
- `ImportInfo`: imported target location, import library, soname, dependent link libraries, propagated languages, CLR mode, multiplicity, and config mapping result.
- `SourceVariables`: placeholder material for command expansion such as object path, depfile path, support dir, target PDBs, and dependency flags.
- `ClassifiedFlags`: a per-source ordered list of flags tagged by classification (`ExecutionFlag`, `BaselineFlag`, `PrivateFlag`, `LocationFlag`) and kind (`Compile`, `Definition`, `Include`, `BuildSystem`, `NotAFlag`).
- Per-target caches such as `OutputNameMap`, `RuntimeBinaryFullNameCache`, `ImportLibraryFullNameCache`, `OutputInfoMap`, `CompileInfoMap`, `ImportInfoMap`, `LanguageStandardMap`, `Pch*` maps, `SystemIncludesCache`, `Configs[config].SourceFlags`, and synthetic dependency storage.

## Control Flow

Construction front-loads only a few tasks. The constructor computes the object directory, converts raw property entry lists into generator-expression-aware `TargetPropertyEntry` objects, captures policy state, initializes linker language hints, and optionally registers generated build-database files for supported generators/configurations.

Most remaining behavior is lazy:

- Name/path queries follow a layered path: `GetFullPath` -> `NormalGetFullPath`/imported fast path -> `GetDirectory` + `GetFullName` -> `GetFullNameInternalComponents` -> property/policy/platform-specific prefix/base/suffix computation.
- Output directory queries go through `GetOutputInfo`, which inserts an empty cache record first to detect self-recursive generator expressions, then fills runtime/import/PDB directories via `ComputeOutputDir` and `ComputePDBOutputDir`.
- Source mutations (`AddSource`, `AddTracedSources`) call `ClearSourcesCache`, invalidating compile-language/source/link-closure-derived caches so later queries recompute against current target state.
- Object mapping is deferred until object names are requested. `GetObjectSources` filters source kinds, ensures `Objects` contains entries for the current config, then delegates filename generation to `cmLocalGenerator::ComputeObjectFilenames`.
- Per-source flag computation in `GetClassifiedFlagsForSource` is a staged pipeline: compiler launcher flags, explicit language flags, target-wide compile/define/include flags, source-local flags, depfile flags, PCH flags, C++ module BMI flags, then command template expansion via `cmRulePlaceholderExpander`.
- Language-standard resolution runs in two passes: explicit `<LANG>_STANDARD` properties are mapped to numeric levels, then compile features may raise the required level and update `LanguageStandardMap`. Paired-language propagation handles OBJC/C and OBJCXX/CUDA/HIP to CXX inheritance.
- PCH generation uses reusable generated support files. `GetPchHeader` writes the synthetic include wrapper, `GetPchSource` writes a trivial translation unit, `GetPchFileObject` maps that TU to an object path, and compile-option helpers substitute `<PCH_HEADER>`/`<PCH_FILE>` placeholders.
- Imported-target access runs through `GetImportInfo`, which maps requested configuration names, lazily computes `ImportInfo`, and returns `nullptr` when an imported target has no usable location/import library for the selected config.
- C++ module support is validated by `CheckCxxModuleStatus`, which first decides whether the target has any scannable sources, then emits targeted fatal errors for missing generator support, missing `CXX`, insufficient standard level, or missing scan-dependency rule support.
- `DiscoverSyntheticTargets` walks link implementation libraries, identifies dependencies exporting interface C++ module file sets, hashes usage context into a synthetic target name, clones enough target state to model BMI production, computes compile features/std-target links for the synthetic target, and records it in a cache to avoid duplication.

Several methods explicitly guard against recursion by inserting empty cache entries before evaluation and reporting fatal errors when a later lookup sees the empty placeholder. This pattern appears in output name, PDB name, and output directory computation.

## Dependencies

Visible direct dependencies in this file are broad and mostly generator-layer specific:

- Target/model state: `cmTarget`, `cmMakefile`, `cmState`, `cmPropertyMap`, `cmTargetPropertyComputer`, `cmTargetTraceDependencies`.
- Generator layers: `cmLocalGenerator`, `cmGlobalGenerator`, `cmGeneratorExpression`, `cmGeneratorExpressionDAGChecker`, `cmGeneratorExpressionInterpreter`, `cmRulePlaceholderExpander`.
- Source/file abstractions: `cmSourceFile`, `cmFileSet`, `cmGeneratorFileSet`, `cmGeneratorFileSets`, `cmGeneratedFileStream`, `cmFileTimes`.
- Link and language support: `cmComputeLinkInformation`, `cmTargetLinkLibraryType`, `cmStandardLevelResolver`, `cmCxxModuleMetadata`, `cmCxxModuleUsageEffects`.
- Utilities: `cmCryptoHash`, `cmList`, `cmSystemTools`, `cmsys/String`, `cmAlgorithms`, `cmStringAlgorithms`.
- Feature/policy/experimental toggles: `cmExperimental`, multiple policy accessors such as CMP0004, CMP0068, CMP0069, CMP0083, CMP0104, CMP0119, CMP0155, CMP0195, CMP0202, CMP0203, CMP0216.

The file also depends heavily on makefile definitions and target properties rather than typed APIs alone. Examples include `CMAKE_<LANG>_*` variables, `*_OUTPUT_DIRECTORY`, `*_OUTPUT_NAME`, `INTERPROCEDURAL_OPTIMIZATION`, `CXX_MODULE_STD`, `EXPORT_BUILD_DATABASE`, `PRECOMPILE_HEADERS_REUSE_FROM`, `COMMON_LANGUAGE_RUNTIME`, and many Apple/Windows-specific properties.

## Integration Points

This implementation is a hub between the logical target graph and generator backends:

- `cmGlobalGenerator` integration: object directory computation, config-directory expansion, manifest population, folder usage, framework-path parsing, C++ module support checks, build-database registration, synthetic target registration through local generators.
- `cmLocalGenerator` integration: feature lookup, include/define/compile-flag assembly, placeholder expansion, object filename computation, output formatting, message emission, target lookup for utilities/object libraries.
- Imported/exported target integration: import-location/path queries, export-safe naming (`GetExportName`, `GetFilesystemExportName`), import-library handling, XCFramework/framework path handling.
- Toolchain integration: relies on `CMAKE_<LANG>_*` definitions for compiler commands, PCH options, depfile flags, linker tool selection, IPO support, runtime library selection, Apple arch defaults, and module scan rules.
- Buildsystem support files: generates PCH headers/sources, module definition files, build database JSON paths, Fortran module directories, manifests, and support-directory-relative outputs.
- Policy and diagnostic plumbing: many invalid states are surfaced immediately through `IssueMessage`/`IssuePolicyWarning`, so generators and callers depend on this file to validate target configuration during generation.

## Risks

- High policy sensitivity: behavior changes across many policies, so subtle policy-status differences can change emitted flags, install-name handling, module scanning, PDB naming, or CUDA defaults.
- Recursion hazards: output names/directories and PDB names evaluate generator expressions against the target itself. The file includes recursion detection, which means mis-specified properties can escalate to fatal generate-time errors.
- Platform divergence: Apple bundles/frameworks, DLL import libraries, AIX archived shared libraries, Visual Studio CLR/PDB behavior, Ninja relink limitations, and Xcode-specific workarounds create many specialized branches that are difficult to reason about holistically.
- Cache invalidation complexity: `ClearSourcesCache` resets many derived maps, but correctness depends on all mutable paths invalidating every affected cache. Missing invalidation would yield stale names, flags, or dependency closures.
- Generated-file side effects: PCH headers/sources and Fortran module directories are created directly from target state during generation. Reuse cycles, timestamp copying, and path stability matter for reproducibility.
- Imported target fragility: `ComputeImportInfo` silently returns no data if config mapping fails or both imported location and import library are absent, so downstream behavior can vary sharply by configuration completeness.
- Module support remains contingent on both toolchain and generator metadata. `ApplyCXXStdTargets` and `DiscoverSyntheticTargets` synthesize additional targets and link entries, increasing graph complexity and making failure modes more indirect.

## Test/Build Signals

This source exposes several concrete build/test signals even though it does not define tests itself:

- Numerous fatal diagnostics provide expected failure surfaces for generator tests: self-referential `OUTPUT_NAME`/`PDB_NAME`/`OUTPUT_DIRECTORY`, invalid `EXPORT_NAME`, unsupported IPO, whitespace-affected CMP0004 links, missing `PRECOMPILE_HEADERS_REUSE_FROM` target, circular PCH reuse, unsupported module generators, missing C++20/module scan support, unknown `LINKER_TYPE`, empty `CUDA_ARCHITECTURES`, and unsupported install-time relinking scenarios.
- Presence of platform-specific branches implies regression coverage should vary by generator and platform family: Xcode, Ninja, Visual Studio, Apple bundles/frameworks, AIX, Windows DLL/import-library flows, ELF/XCOFF chrpath flows.
- Build-database support is feature-gated by `EXPORT_BUILD_DATABASE`, experimental support, and generator capability, so tests can validate that files are registered only when all three conditions hold.
- Synthetic module-target creation, PCH artifact generation, manifest population, and Fortran module directory creation are observable generation outputs suitable for integration tests.
- Several comments reference bootstrap limitations, deprecated behavior, or known workarounds (`CMP0026` note, Xcode config workaround, bootstrap def-file limitation), indicating historically sensitive paths that deserve dedicated build coverage.
