# Research: sources/cmake/Source/cmDyndepCollation.cxx

## Purpose
Implements collation and export of dynamic dependency metadata for C++ modules. It gathers per-target source/module facts into JSON, parses that JSON back into an internal export structure, and emits build-database, install-script, and export-property artifacts from scanner results.

## Important APIs/Data Structures
- `AddCollationInformation`, `ParseExportInfo`, `WriteDyndepMetadata`, `IsObjectPrivate`, `IsBmiOnly`.
- Internal structs: `TdiSourceInfo`, `SourceInfo`, `CxxModuleFileSet`, `CxxModuleDatabaseInfo`, `CxxModuleBmiInstall`, `CxxModuleExport`, `CxxModuleExportOutputHelper`, `cmCxxModuleExportInfo`.
- Helper functions build JSON for sources, build-database info, BMI installation, and export sets.

## Control Flow
`AddCollationInformation` walks target sources and file sets, classifies C++ module-related outputs, and serializes generator facts into JSON. `ParseExportInfo` rebuilds a typed in-memory representation from that JSON. `WriteDyndepMetadata` then merges actual scan results (`cmScanDepInfo`) with that metadata to update module compilation databases, write imported-module properties and manifests for exports, generate BMI install scripts, and validate public/private module dependency rules.

## Dependencies
Depends on a large slice of generator/export infrastructure: `cmGeneratorTarget`, file sets, install/export generators, build databases, JSON, `cmScanDepInfo`, `cmCxxModuleMetadata`, and many path/output helpers.

## Integration Points
This file is a central bridge between target-generation metadata, scan-dependency results, export/install generation, and C++ module manifests. It coordinates both build-tree and install-tree module metadata emission.

## Risks
The logic is structurally complex and highly stateful. Correctness depends on matching object paths, file-set visibility, export destinations, and module names across multiple subsystems. Failures often surface as delayed build/install/export errors rather than immediate configure-time issues.

## Test/Build Signals
Strong signals include public-vs-private module validation, BMI-only handling, build-database placeholder elimination, manifest writing, export property generation, and install script emission. The many fatal error messages provide concrete regression anchors.
