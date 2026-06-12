# Research: sources/cmake/Source/cmExportInstallPackageInfoGenerator.cxx

## Purpose
Implements install-tree package-info/CPS export generation, including relocatable package paths, optional per-configuration JSON companion files, file-set include extraction, and C++ module manifest references.

## Important APIs/data structures
- `GenerateMainFile()` builds the primary package JSON.
- `GenerateImportTargetsConfig()` builds per-config JSON files when needed.
- `GenerateImportPrefix()` computes the CPS `cps_path`.
- `GetFileSetDirectory()` and `GenerateFileSetProperties()` translate install file sets into CPS component metadata.
- `RequiresConfigFiles` tracks whether per-config JSON files are necessary.

## Control flow
- Collects install export targets, validates package arguments, computes a relocatable package path, and emits one component per exported target.
- Marks `RequiresConfigFiles` when non-interface targets or C++ modules demand config-specific data.
- De-duplicates include directories and writes file-set-derived include entries into components.
- For config files, emits only configuration-specific component fragments keyed by export name.
- Rejects absolute `DESTINATION` values outside the install prefix and rejects context-sensitive C++ module file-set destinations.

## Dependencies
- Depends on `cmExportInstallFileGenerator` for install-context path/property harvesting.
- Depends on `cmExportPackageInfoGenerator` for CPS document assembly and serialization.
- Uses `Json::Value`, `cmInstallFileSetGenerator`, and `cmOutputConverter`.

## Integration points
- Install-tree counterpart to `cmExportBuildPackageInfoGenerator`.
- Uses `@prefix@` rather than CMake’s `_IMPORT_PREFIX`, matching CPS/package-info conventions.

## Risks
- `RequiresConfigFiles` is driven by multiple concerns, so it is easy for future features to forget to toggle it.
- File-set handling is partial: header include directories are surfaced directly, while C++ modules drive manifest generation and extra side files.

## Test/build signals
- Good regression targets include absolute-vs-relative destination handling, include-directory de-duplication, and config-file generation triggers.
- CPS JSON plus module-manifest path generation should be validated with golden outputs.
