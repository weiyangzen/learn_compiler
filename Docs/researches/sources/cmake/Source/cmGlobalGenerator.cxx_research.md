# Research: sources/cmake/Source/cmGlobalGenerator.cxx

## Purpose
`cmGlobalGenerator.cxx` implements the base generator lifecycle for CMake's whole-project generation pass. It owns configuration bootstrapping, language enablement, generator object construction, dependency graph computation, build command dispatch, artifact bookkeeping, and post-generation summary outputs. Concrete generators inherit this behavior and override only platform-specific pieces.

## Important APIs/Data Structures
- `cmGlobalGenerator::cmGlobalGenerator` initializes generator capability flags and resets `cmState` generator-mode bits such as `SetNMake`, `SetMSYSShell`, and `SetWindowsShell`.
- `FindMakeProgram`, `SelectMakeProgram`, and `GenerateBuildCommand` form the abstraction around native build tool discovery and invocation.
- `EnableLanguage` is the core language bootstrapping routine. It tracks `LanguagesInProgress`, `LanguagesReady`, `ExtensionToLanguage`, `LanguageToOutputExtension`, `RustEmitToOutputExtension`, and `LanguageToLinkerPreference`.
- `Configure`, `Compute`, and `Generate` are the three high-level pipeline stages.
- `TargetDependencies`, `TargetOrderIndex`, `GetTargetDirectDepends`, `ComputeTargetDepends`, `ComputeTargetOrder`, `GetTargetsForProject`, and `AddTargetDepends` hold and traverse the inter-target dependency DAG.
- `ProjectMap`, `Makefiles`, `LocalGenerators`, `MakefileSearchIndex`, and `LocalGeneratorSearchIndex` connect the global generator to directory-level generators and makefiles.
- `DirectoryContentMap`, `RuleHashes`, `GeneratedFiles`, `FilenameTargetDepends`, `RuntimeDependencySets`, and `RealPaths` cache generated file manifests, rule rebuild fingerprints, source-to-target relationships, runtime dependency sets, and canonical path lookups.

## Control Flow
- Construction sets conservative defaults, clears generator-type flags in `cmState`, and prepares a JSON writer when bootstrap restrictions do not apply.
- `Configure` resets generator-owned state, creates the root `cmMakefile`, runs `cmMakefile::Configure`, enforces directory rules, and then injects default global targets into every makefile.
- `EnableLanguage` performs the bulk of platform/compiler initialization:
  - establishes `CMAKE_PLATFORM_INFO_DIR`;
  - loads `CMakeSystem.cmake` and, when needed, `CMakeDetermineSystem.cmake`;
  - hands instance/platform/toolset settings to virtual hooks;
  - finds the native build tool;
  - loads compiler-detection, compiler-information, test-compiler, and optional linker-information modules for each requested language;
  - updates internal extension/output/linker-preference maps;
  - records enabled languages for later try-compile reuse.
- `Compute` validates unsupported cache variables, finalizes target configuration, creates local and generator targets, computes helper/generated artifacts, initializes Qt autogen and synthetic targets when enabled, traces dependencies, validates source/type invariants, and computes `TargetDependencies` plus topological `TargetOrderIndex`.
- `Generate` walks every local generator to emit build files, install rules, and test files, then writes export files, rule hashes, summary metadata, and extra-generator output.
- `Build` changes into the binary directory, synthesizes one or more native build commands, optionally runs a clean step first, executes commands through `cmSystemTools::RunSingleCommand`, and streams or buffers output depending on `outputMode`.

## Dependencies
- Heavy dependencies on `cmMakefile`, `cmLocalGenerator`, `cmGeneratorTarget`, and `cmState` define nearly all upstream/downstream interactions.
- `cmSystemTools` is the main OS/process/filesystem utility layer for command execution, path normalization, environment variables, timestamps, directory scans, and deletion.
- `cmComputeTargetDepends` populates the direct dependency graph.
- Feature-specific integrations include `cmQtAutoGenGlobalInitializer`, `cmExportBuildFileGenerator`, `cmInstallRuntimeDependencySet`, `cmCPackPropertiesGenerator`, `cmInstallSbomExportGenerator`, `cmSyntheticTargetCache`, and optional JSON/file-lock support outside bootstrap builds.

## Integration Points
- Subclasses override `CreateLocalGenerator`, `FindMakeProgram`, `GenerateBuildCommand`, `AddExtraIDETargets`, `ComputeTargetObjectDirectory`, `PrintBuildCommandAdvice`, `EnableLanguage`, and feature-query methods such as `SupportsDefaultBuildType`.
- `cmake` calls into `Configure`, `Compute`, `Generate`, and `Build`; conversely this file updates cache entries, progress status, and fatal diagnostics back through the `cmake` instance.
- Local generators consume the computed target order and dependency maps via `GetLocalGeneratorTargetsInOrder` and `GetTargetDirectDepends`.
- Export/install/test packaging subsystems rely on the post-target-generation hooks executed here.

## Risks
- `EnableLanguage` is broad and stateful; failures in module loading, cache consistency, or compiler discovery can leave partially initialized language state unless callers respect fatal-error guards.
- `ComputeTargetOrder` assumes `TargetDependencies` is complete and acyclic after `cmComputeTargetDepends`; stale or missing dependency entries would break ordering assertions.
- `RegisterTargetDirectory` only detects the first collision in a target directory bucket, so downstream consumers need to issue warnings or enforce uniqueness separately.
- Rule hash persistence intentionally preserves hashes for disabled features when outputs still exist; this avoids unnecessary deletion but can make rebuild behavior harder to reason about.
- `Build` assumes generators return sensible command lists; multi-command clean/build flows or malformed commands propagate generator bugs directly into runtime behavior.

## Test/Build Signals
- The file contains many explicit fatal paths for missing `CMAKE_MAKE_PROGRAM`, missing compiler modules, missing compilers, unsupported cache variables, and failed build-command execution.
- `TryCompile` and compiler test module loading are primary validation signals that a generator/language combination is actually usable.
- `CheckTargetsForMissingSources`, `CheckTargetsForType`, `CheckTargetProperties`, and rule-hash invalidation provide pre-generation and post-generation correctness checks.
- Generated outputs such as `CMakeRuleHashes.txt`, `TargetDirectories.txt`, `Labels.txt`, `Labels.json`, export files, and `CPackProperties.cmake` act as observable build artifacts confirming the main pipeline executed successfully.
