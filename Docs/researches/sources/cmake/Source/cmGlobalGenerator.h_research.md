# Research: sources/cmake/Source/cmGlobalGenerator.h

## Purpose
`cmGlobalGenerator.h` declares the base class for CMake's project-wide generators. It defines the virtual interface used by generator families, the shared state needed to coordinate local generators and targets, and the caches/registries that support language setup, dependency ordering, build command generation, and generated-file tracking.

## Important APIs/Data Structures
- Core lifecycle methods: `Configure`, `Compute`, `Generate`, `EnableLanguage`, `Build`, `Open`, and `GenerateBuildCommand`.
- Generator customization hooks: `CreateLocalGenerator`, `CreateLinkLineComputer`, `SetGeneratorInstance`, `SetGeneratorPlatform`, `SetGeneratorToolset`, `FindMakeProgram`, `AddExtraIDETargets`, `ComputeTargetObjectDirectory`, `AppendDirectoryForConfig`, and many capability predicates like `IsMultiConfig`, `SupportsCustomCommandDepfile`, and `SupportsDefaultBuildType`.
- Nested `GeneratedMakeCommand` wraps command argument vectors plus the `RequiresOutputForward` flag and formatting helpers.
- `FrameworkDescriptor` and `FrameworkFormat` capture parsed Apple framework paths and their derived link/path forms.
- `TargetDependSet`, `TargetDirectoryRegistration`, `GlobalTargetInfo`, `DirectoryContent`, `RuleHash`, and several search-index typedefs define the central data model.
- Member collections such as `Makefiles`, `LocalGenerators`, `ProjectMap`, `TargetDependencies`, `TargetOrderIndex`, `GeneratedFiles`, `RuntimeDependencySets`, and language/extension maps are the persistent state backing the implementation in `cmGlobalGenerator.cxx`.

## Control Flow
- The header lays out a three-phase generator protocol:
  - configure the directory tree and makefiles;
  - compute generator targets, dependencies, and metadata;
  - generate buildsystem outputs and optional external/IDE artifacts.
- Language enablement is intentionally split: `SetLanguageEnabledFlag` records the language early for try-compile behavior, while `SetLanguageEnabledMaps` later copies fully resolved compiler/platform data into internal maps.
- Dependency traversal is exposed through `GetTargetDirectDepends`, `TargetOrderIndexLess`, `GetTargetsForProject`, and `AddTargetDepends`, enabling subclasses like the GHS generator to reuse common dependency data but impose their own ordering.
- Build entry points are abstracted so subclasses can reinterpret native command shape while the base class still owns the generic `Build` orchestration.

## Dependencies
- Public includes expose substantial coupling to `cmLocalGenerator`, `cmStateSnapshot`, `cmTarget`, `cmTargetDepend`, `cmSystemTools`, `cmXcFramework`, and other foundational CMake types.
- Forward declarations cover many collaborating subsystems: `cmGeneratorTarget`, `cmExportBuildFileGenerator`, `cmExternalMakefileProjectGenerator`, `cmInstallRuntimeDependencySet`, `cmQtAutoGenGlobalInitializer`, and `cmLinkLineComputer`.
- Non-bootstrap builds additionally depend on JSON output support and `cmFileLockPool`.

## Integration Points
- Every concrete generator subclass in `Source/` inherits from this class directly or indirectly and is expected to implement the native-generator hooks declared here.
- `cmGlobalGeneratorFactory` and related factory helpers construct subclasses behind this interface.
- `cmake` owns the global generator instance and queries it for build commands, generator metadata, and configuration/build behavior.
- `cmLocalGenerator`, `cmMakefile`, and `cmGeneratorTarget` instances are created, indexed, and queried through the APIs declared here.

## Risks
- The header exposes a very wide virtual surface, so subclass authors can accidentally violate base-class assumptions if they override behavior without preserving contracts around state initialization, build command semantics, or dependency data.
- Many caches and registries are mutable shared state across the configure/compute/generate phases; stale state is a risk if callers reuse a generator without honoring `ClearGeneratorMembers`.
- Some helper methods return references into internal maps (`GetTargetDirectDepends`, `GetDirectoryContent`, `GetFilenameTargetDepends`), so misuse after lifecycle resets could create dangling assumptions even if references remain technically valid.

## Test/Build Signals
- Capability predicates and default implementations provide clear expectations for subclass-specific tests: build database support, multi-config behavior, depfile support, platform/toolset handling, and known object file locations.
- The explicit state members named in this header indicate which artifacts or caches tests can inspect indirectly: target order, generated file manifests, export sets, runtime dependency sets, rule hashes, and path caches.
- The presence of compiler/language maps and framework helpers signals that meaningful tests should cover cross-language source recognition, output extension resolution, and platform-specific path parsing.
