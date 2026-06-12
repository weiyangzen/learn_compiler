# Research: sources/cmake/Source/cmInstallCommand.cxx

## Purpose
Implements the main `install()` command parser and dispatcher, translating many subcommand signatures into concrete install generator objects and related export/runtime metadata.

## Important APIs/Data Structures
- `cmInstallCommand` enables the install target and dispatches through a `cmSubcommandTable`.
- `Helper` centralizes default component resolution, context capture, file normalization, and destination inference (`GetRuntimeDestination`, `GetLibraryDestination`, `GetDestinationForType`, etc.).
- `RuntimeDependenciesArgs` and `RuntimeDependenciesArgHelper` parse `file(GET_RUNTIME_DEPENDENCIES)`-style filters embedded in install signatures.
- Factory helpers create `cmInstallTargetGenerator`, `cmInstallFilesGenerator`, and `cmInstallFileSetGenerator`.
- Major handlers include `HandleScriptMode`, `HandleTargetsMode`, `HandleImportedRuntimeArtifactsMode`, `HandleFilesMode`, `HandleDirectoryMode`, `HandleExportAndroidMKMode`, `HandleExportMode`, `HandlePackageInfoMode`, `HandleRuntimeDependencySetMode`, and `HandleSbomMode`.

## Control Flow
The top-level command allows empty argument lists, enables install support, then dispatches on the first token. Each handler parses generic and mode-specific arguments using `cmArgumentParser` and `cmInstallCommandArguments`, validates required destinations, file names, export names, runtime dependency rules, or feature gates, then allocates the appropriate install generator objects on the makefile/global generator. `HandleTargetsMode` is the deepest path: it parses per-artifact sections, resolves targets, export sets, runtime dependency sets, file sets, and default destinations, then creates specialized generators for libraries, runtimes, bundles, headers, file sets, C++ module BMIs, exports, and dependency harvesting.

## Dependencies
This file depends on most of the install subsystem: `cmInstall*Generator` classes, `cmInstallCommandArguments`, `cmInstallDirs`, `cmRuntimeDependencyArchive`, `cmExportSet`, `cmTarget`, `cmGlobalGenerator`, `cmExperimental`, `cmPackageInfoArguments`, `cmSbomArguments`, `cmPolicies`, and the generic argument parser framework.

## Integration Points
This is the orchestration hub for installation behavior. It interfaces with target metadata, export sets, global install component tracking, runtime dependency analysis, experimental feature gates, and all concrete install generator classes in this subset.

## Risks
The file is large and branch-heavy, so argument interactions are easy to regress. Many code paths depend on platform conventions, policy states, and experimental features. It also contains duplicated or suspicious patterns in the extracted text, such as repeated parsing blocks and repeated declarations around package-info/SBOM handling, which increases maintenance risk even if the current file still compiles in context.

## Test/Build Signals
This file needs broad behavioral coverage rather than just build success: each install signature, per-artifact section, runtime dependency mode, export mode, and experimental feature path should be exercised. Because it only wires generators together, failures often surface in generated install scripts rather than at compile time.
