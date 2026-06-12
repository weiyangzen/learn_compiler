# Research: sources/cmake/Source/cmQtAutoGenGlobalInitializer.cxx

## Purpose
This file performs top-level discovery for CMake's Qt autogen pipeline. It walks all local generators and eligible targets, decides whether `AUTOMOC`, `AUTOUIC`, or `AUTORCC` can actually run, creates one `cmQtAutoGenInitializer` per valid target, and optionally provisions global `autogen` and `autorcc` utility targets.

## Important APIs/Data Structures
- `cmQtAutoGenGlobalInitializer::cmQtAutoGenGlobalInitializer(...)` scans `cmLocalGenerator` and `cmGeneratorTarget` objects, filters supported target kinds, checks properties such as `AUTOMOC`, `AUTOUIC`, `AUTORCC`, and creates per-target initializers.
- `GetOrCreateGlobalTarget(...)` synthesizes utility targets and propagates the global `AUTOGEN_TARGETS_FOLDER` property.
- `AddToGlobalAutoGen(...)` and `AddToGlobalAutoRcc(...)` wire per-target helper targets into the global aggregate targets.
- `GetCompilerFeatures(...)` caches `CompilerFeaturesHandle` objects per executable path and configuration after probing `<tool> -h`; this is later used to infer tool capabilities such as `rcc --list`.
- `Initializers_`, `GlobalAutoGenTargets_`, `GlobalAutoRccTargets_`, and `CompilerFeatures_` hold the discovered work graph.

## Control Flow
- Construction is the main analysis phase.
- For each local generator, the code first reads `CMAKE_GLOBAL_AUTOGEN_TARGET` and `CMAKE_GLOBAL_AUTORCC_TARGET` settings and remembers target names.
- It then iterates generator targets, keeps only buildable C/C++ target kinds, rejects imported and C# targets, and clears the source cache to avoid stale source-language state.
- For enabled autogen properties, it resolves Qt version with `cmQtAutoGenInitializer::GetQtVersion(...)`, validates whether moc/uic/rcc are available, emits author diagnostics when autogen was requested but Qt is not usable, and constructs `cmQtAutoGenInitializer` only for still-valid generators.
- `InitializeCustomTargets()` creates global targets first, then delegates per-target initialization to each initializer.
- `SetupCustomTargets()` runs the second phase that writes metadata and finalizes target wiring.

## Dependencies
- Depends on CMake generator/model classes: `cmLocalGenerator`, `cmGeneratorTarget`, `cmMakefile`, `cmTarget`, `cmState`.
- Delegates detailed target setup to `cmQtAutoGenInitializer`.
- Uses `cmSystemTools::RunSingleCommand` and filesystem checks to validate tool executables.
- Uses `cmQtAutoGen` helpers for quoted commands, tool-name formatting, and shared config-string types.

## Integration Points
- Consumes target and directory properties from normal CMake target configuration.
- Produces `cmQtAutoGenInitializer` instances that later emit `AutogenInfo.json` and `AutoRcc_*_Info.json`.
- Injects global utility targets into the generated build graph when users request project-wide autogen/autorcc entry points.
- Feeds executable feature caches back into per-target initialization so runtime generators can adapt to Qt tool capabilities.

## Risks
- Executable capability detection shells out during generation; missing tools or broken `-h` behavior immediately disable or fail parts of autogen.
- The constructor mixes discovery, validation, diagnostics, and object creation; regressions here can silently drop autogen for a target.
- Source cache clearing is subtle but necessary for object-library interactions; removing it would create stale dependency graphs.
- The valid-Qt test is intentionally narrow to majors 4, 5, and 6, so future Qt major upgrades require code changes.

## Test/Build Signals
- Emits author diagnostics when autogen is enabled without a usable Qt package or executable.
- Fails early from `GetCompilerFeatures(...)` if executables do not exist or cannot be run.
- The split `InitializeCustomTargets()`/`SetupCustomTargets()` lifecycle is a strong build signal: construction discovers work, initialization creates targets, setup writes final metadata.
