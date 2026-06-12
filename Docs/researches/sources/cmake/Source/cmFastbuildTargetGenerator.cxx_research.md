# Research: sources/cmake/Source/cmFastbuildTargetGenerator.cxx

## Purpose
`cmFastbuildTargetGenerator.cxx` implements the shared FASTBuild target-generation substrate used by both normal build targets and utility/global/interface targets. It selects the concrete generator subtype, translates CMake custom commands into FASTBuild `Exec`/alias nodes, handles script-file emission, performs dependency remapping for duplicated outputs, emits macOS bundle copy nodes, and registers extra clean artifacts with the global FASTBuild generator.

## Important APIs/data structures
- `cmFastbuildTargetGenerator::New(cmGeneratorTarget*, std::string)`: factory that dispatches to `cmFastbuildNormalTargetGenerator` for executable/library/object targets and to `cmFastbuildUtilityTargetGenerator` for utility/global/interface targets.
- `cmFastbuildTargetGenerator::GenerateCommands(FastbuildBuildStep)`: core helper that converts CMake custom commands for one build phase into `FastbuildExecNodes`, plus a phase alias.
- `FastbuildBuildStep`: phase discriminator for `PRE_BUILD`, `PRE_LINK`, `POST_BUILD`, and `REST`.
- `FastbuildExecNode`, `FastbuildExecNodes`, `FastbuildCopyNode`, `FastbuildTargetDep`: FASTBuild-facing graph objects populated here.
- `OutputsToReplace` and `OutputToExecName`: maps used to rewrite dependencies when multiple custom commands would otherwise claim the same disk output, which FASTBuild does not tolerate.
- `MacOSXContentGeneratorType`: callback adapter for `cmOSXBundleGenerator` that emits `FastbuildCopyNode` entries for bundle/framework content.
- `AddOutput`, `GetDepends`, `MakeCustomLauncher`, `GetDepsCheckExec`, `AdditionalCleanFiles`: major helpers for output modeling, dependency extraction, rule launchers, multi-output validation execs, and cleanup registration.

## Control flow
1. `New` inspects `cmGeneratorTarget::GetType()` and creates the concrete generator subclass.
2. The constructor caches the local FASTBuild generator, direct target dependencies, config string, and a per-config macOS content generator callback.
3. `GenerateCommands` chooses the relevant custom commands for the requested phase:
   `PRE_BUILD`/`PRE_LINK`/`POST_BUILD` come from target command lists; `REST` is derived from source-file custom commands.
4. For each custom command it constructs `cmCustomCommandGenerator`, computes a stable hashed exec name via `GetCustomCommandTargetName`, builds shell command lines, and writes them to a generated script file.
5. `GetDepends` resolves file-level and target-level dependencies, including outputs/byproducts produced by other custom commands and imported utility executables.
6. `AddOutput` models outputs and byproducts, decides between normal output tracking and `ExecAlways`, and optionally inserts a synthetic deps-check exec for multi-output commands.
7. After node creation, generated outputs and dependent filenames are remapped through `OutputsToReplace`/`OutputToExecName` so downstream nodes depend on unique FASTBuild producers.
8. Platform helpers such as `MacOSXContentGeneratorType::operator()` and `GetAppleTextStubCommand` add auxiliary copy/text-stub actions for Apple bundle/import-library cases.

## Dependencies
- CMake command-generation infrastructure: `cmCustomCommand`, `cmCustomCommandGenerator`, `cmGeneratorExpression`, `cmRulePlaceholderExpander`, `cmLocalGenerator`, `cmMakefile`.
- FASTBuild integration types and services: `cmGlobalFastbuildGenerator`, `cmLocalFastbuildGenerator`, `Fastbuild*` node structs, shell-path helpers, cleaning registry.
- Target/model metadata: `cmGeneratorTarget`, `cmTarget`, `cmStateEnums`, `cmSourceFile`, `cmGlobalCommonGenerator`.
- Filesystem and hashing utilities: `cmCryptoHash`, `cmSystemTools`, `cmsys::ofstream`.
- Apple-specific integration: `cmOSXBundleGenerator`.

## Integration points
- Called by concrete subclasses in their `Generate()` implementations to materialize custom-command phases.
- Registers produced exec/check/copy nodes into `cmGlobalFastbuildGenerator` via `AddTarget` and cleanup sets via `AddFileToClean`/`AllFoldersToClean`.
- Uses `RULE_LAUNCH_CUSTOM` and other Makefile/target properties to preserve CMake launcher behavior.
- Supplies bundle content through `cmOSXBundleGenerator` callback integration instead of duplicating bundle layout logic locally.
- Feeds IDE and later target-generation stages through consistent FASTBuild node naming and dependency aliasing.

## Risks
- The duplicate-output workaround is stateful and string-based; subtle mismatches in path normalization could leave stale dependencies pointing at real files instead of remapped exec outputs.
- `GenerateCommands` returns `{}` immediately when a command phase yields an empty command line set, which can suppress later commands from that same phase if not carefully preserved by callers.
- Dependency resolution mixes file paths, target names, byproducts, and imported-target artifacts; incorrect classification can cause either under-ordering or unnecessary rebuilds.
- Script-file generation depends on shell-specific escaping toggles in `cmLocalGenerator`; regressions here are likely platform-specific.
- FASTBuild’s inability to represent some CMake custom-command semantics directly is papered over with dummy outputs and pre-check execs, which adds maintenance burden.

## Test/build signals
- Inline comments reference behavioral coverage in `BundleTest`, `RunCMake.ExternalProject:EnvVars-build`, `RunCMake.CMakePresetsBuild`, `RunCMake.BuildDepends`, `OutDir`, `CustomCommand`, `ObjectLibrary / complexOneConfig`, and `complex`.
- `GetAppleTextStubCommand` logs and errors if program/argument splitting fails, indicating build-time failure visibility for Apple import-stub handling.
- `AdditionalCleanFiles` consumes `ADDITIONAL_CLEAN_FILES`, so clean-target behavior is part of the effective contract even though it is not explicitly unit-tested here.
