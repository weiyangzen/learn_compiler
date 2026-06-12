# Research: sources/cmake/Source/cmGlobalNinjaGenerator.h

## Purpose
`cmGlobalNinjaGenerator.h` declares the public and protected contract for CMake’s Ninja global generators. It defines the single-config `cmGlobalNinjaGenerator` and the derived multi-config `cmGlobalNinjaMultiGenerator`, along with the data structures, feature queries, stream abstractions, and target-emission hooks needed to serialize CMake’s global build graph into Ninja manifests.

## Important APIs and data structures
- Generator identity and factory:
  - `GetActualName()`, `GetDocumentation()`, `NewFactory()`
  - target-name hooks like `GetAllTargetName()`, `GetInstallTargetName()`, `GetCleanTargetName()`, `GetTestTargetName()`, and related package/rebuild names.
- Main lifecycle methods:
  - `CreateLocalGenerator(cmMakefile*)`
  - `EnableLanguage(...)`
  - `Generate()`
  - `GenerateBuildCommand(...)`
  - `FindMakeProgram(cmMakefile*)`
- File-stream abstraction:
  - `GetImplFileStream`, `GetConfigFileStream`, `GetDefaultFileStream`, `GetCommonFileStream`, `GetRulesFileStream`
  - these make the core generator agnostic to whether output goes into a single `build.ninja` or multiple per-config manifests.
- Low-level Ninja emission and encoding APIs:
  - static writers `Indent`, `WriteDivider`, `WriteComment`, `WriteRule`, `WriteVariable`, `WriteInclude`, `WriteDefault`, `WriteBuild`
  - path and literal normalization helpers `EncodeRuleName`, `EncodeLiteral`, `EncodePath`, `ConvertToNinjaPath`, `ConvertToNinjaAbsPath`
- Custom-command and content-copy support:
  - `AddRule`, `HasRule`, `AddCustomCommandRule`, `AddMacOSXContentRule`
  - `WriteCustomCommandBuild(...)`
  - `WriteMacOSXContentBuild(...)`
- Dependency and graph helpers:
  - `SeenCustomCommand`, `SeenCustomCommandOutput`, `AddAssumedSourceDependencies`
  - `AppendTargetOutputs`, `AppendTargetDepends`, `AppendTargetDependsClosure`
  - `OrderDependsTargetForTarget`, `OrderDependsTargetForTargetPrivate`
  - `ComputeTargetDependsClosure(...)`
- Feature and capability queries:
  - depfile support, linker dependency support, build database support, short object names, direct console support, implicit outputs, manifest restat, multiline depfiles, CWD-dependent edges, cross-config and default-config support, C++ module support, IPO support.
- `ByConfig` nested state:
  - `AdditionalCleanFiles`
  - seen custom command set
  - `TargetDependsClosures` map keyed by `TargetDependsClosureKey { Target, Config, GenexOutput }`
  - per-config alias maps and byproducts-for-clean.
- `cmGlobalNinjaMultiGenerator` additions:
  - multi-config identity methods
  - alias and config-directory rewriting
  - per-config/common/default stream accessors
  - config file naming helpers
  - default-build-type and cross-config support hooks
  - private stream maps for implementation and config files.

## Control flow
1. CMake constructs a Ninja global generator through the declared factory.
2. The generator creates `cmLocalNinjaGenerator` instances through `CreateLocalGenerator()`, then enables languages and eventually calls `Generate()`.
3. The API shape shows a two-layer emission model:
  - low-level static writers produce valid Ninja syntax;
  - higher-level target and built-in-target helpers orchestrate what gets written and to which stream.
4. Stream indirection is a major control-flow feature in the header. The base class assumes a single build stream by default, but exposes virtual accessors so `cmGlobalNinjaMultiGenerator` can redirect output into per-config manifests while preserving shared generation logic.
5. Dependency closure support is explicitly cached in `ByConfig::TargetDependsClosures`, which indicates that repeated closure computation is part of target emission flow and must be scoped by config and genex-output mode.
6. Clean-target and alias handling are also split between config-independent and per-config state, allowing the same top-level APIs to work for both single- and multi-config generators.
7. The multi-config subclass overrides key routing points such as `IsMultiConfig()`, `BuildAlias()`, `ConfigDirectory()`, `GetCMakeCFGIntDir()`, `AppendNinjaFileArgument()`, and stream-open/close methods, making configuration-specific manifest layout part of polymorphic control flow rather than ad hoc branching.

## Dependencies
- Inheritance from `cmGlobalCommonGenerator` and use of `cmGlobalGeneratorFactory`.
- Declared collaboration with `cmLocalGenerator`, `cmLocalNinjaGenerator`, `cmGeneratorTarget`, `cmCustomCommand`, `cmMakefile`, `cmGeneratedFileStream`, and `cmake`.
- Uses core CMake types such as `cmStateSnapshot`, `cmBuildOptions`, `GeneratedMakeCommand`, and `cmCxxModuleExportInfo`.
- Depends on STL containers for extensive state management: `map`, `set`, `unordered_map`, `unordered_set`, `vector`, and `unique_ptr`.

## Integration points
- `CreateLocalGenerator()` ties the global generator to the local Ninja generator implementation.
- Build invocation integration happens through `GenerateBuildCommand(...)`, which higher-level CMake build entry points can call uniformly across generator families.
- The depfile, C++ module, and build-database capability functions expose generator behavior to other CMake components deciding whether certain features can be used.
- Built-in target name hooks integrate this generator into shared CMake conventions for `all`, `clean`, `install`, `package`, `test`, and regeneration-related targets.
- Multi-config stream routing integrates with consumers that expect config-specific manifests while preserving the same global emission contract.

## Risks
- The header exposes a wide mutable state surface. Incorrect sequencing between language enablement, make-program detection, generation, and stream lifetime could break invariants.
- The combination of config-independent and per-config alias/clean/dependency state creates opportunities for stale or inconsistent data if implementation code fails to clear the right map at the right time.
- Many behaviors are virtual and split across base/derived classes. Extension mistakes can easily produce partial overrides, such as changing manifest routing without changing alias or rebuild-manifest semantics.
- Static low-level writers are intentionally generic, so they do not encode all semantic invariants. Callers must supply consistent rules, outputs, depfiles, and path encodings.

## Test/build signals
- The header advertises several runtime-testable capability signals:
  - `SupportsCustomCommandDepfile`
  - `SupportsLinkerDependencyFile`
  - `SupportsBuildDatabase`
  - `SupportsDirectConsole`
  - `SupportsImplicitOuts`
  - `SupportsManifestRestat`
  - `SupportsMultilineDepfile`
  - `SupportsCWDDepend`
- Required Ninja version helpers in the header are explicit build signals because implementation code can compare the detected Ninja version against them:
  - minimum base version `1.3`
  - newer requirements for console pool, implicit outputs, dyndeps, code page, metadata-on-regeneration, and other advanced features.
- Multi-config helpers such as `SupportsDefaultBuildType`, `SupportsCrossConfigs`, and `SupportsDefaultConfigs` signal build-system shape to the rest of CMake.
