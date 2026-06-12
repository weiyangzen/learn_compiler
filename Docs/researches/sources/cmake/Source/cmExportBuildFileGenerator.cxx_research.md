# Research: sources/cmake/Source/cmExportBuildFileGenerator.cxx

## Purpose
Implements common build-tree export behavior for generators that emit either CMake config files, Android.mk fragments, package-info files, or SBOM documents.

## Important APIs/data structures
- `TargetExport` and internal `TargetExportPrivate` pair target names with optional XCFramework locations.
- Core methods: `Compute`, `CollectExports`, `SetImportLocationProperty`, `HandleMissingTarget`, `FindExportInfo`, and build-context property-population helpers.
- Maintains `Targets`, `ExportSet`, `Exports`, `LG`, and `CxxModulesDirectory`.

## Control flow
- `Compute()` binds the current `cmLocalGenerator` and asks the export set to compute if present.
- `CollectExports()` resolves declared target names to generator targets, deduplicates them through `ExportedTargets`, records private export state, and emits diagnostics on duplicates.
- `SetImportLocationProperty()` emits either `IMPORTED_OBJECTS` for object libraries or runtime/import-library paths for normal targets.
- `HandleMissingTarget()` either resolves a unique external export/namespace reference or emits a fatal error for ambiguous/missing export topology.
- Build-context property helpers populate build-interface include, link, source, and file-set properties.

## Dependencies
- Uses `cmExportSet`, `cmGeneratorTarget`, `cmLocalGenerator`, `cmTargetExport`, `cmGeneratorFileSets`, and `cmGeneratorExpression`.

## Integration points
- Serves as the build-tree backend for several concrete exporters in this subset.
- Coordinates with `cmGlobalGenerator` build-export-set registries to resolve cross-export references.

## Risks
- Object libraries degrade to interface libraries when object-file locations are unavailable, which changes consumer semantics.
- Missing-target resolution depends on namespace/export-set uniqueness; ambiguous project exports are treated as user errors.

## Test/build signals
- Duplicate-target, missing-target, and ambiguous-export diagnostics are explicit regression targets.
- Build-path emission for object libraries, DLL import libraries, and XCFramework hints deserves platform-sensitive test coverage.
