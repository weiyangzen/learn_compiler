# Research: sources/cmake/Source/cmExportBuildCMakeConfigGenerator.cxx

## Purpose
Implements build-tree export generation in native CMake package-config format. It emits imported targets, interface properties, file sets, per-configuration import properties, and auxiliary C++ module include files.

## Important APIs/data structures
- `GenerateMainFile()` is the main orchestrator.
- `GenerateImportTargetsConfig()` emits per-config `IMPORTED_*` properties.
- `GetFileSetDirectories()` and `GetFileSetFiles()` materialize interface file sets.
- `GenerateCxxModuleConfigInformation()` and `GenerateImportCxxModuleConfigTargetInclusion()` manage side files for module metadata.

## Control flow
- Collects exported targets, computes the expected-target guard block, and bumps required CMake version when interface-library support is needed.
- For each export, emits the imported target declaration, gathers build-interface properties and file-set properties, then writes them into the main file.
- Chooses a C++ module include-set name from the export-set name or a stable hash of target names.
- Appends inline per-config import-property blocks for every configuration, then writes per-config C++ module inclusion files and missing-target checks.
- File-set helpers reject context-sensitive C++ module directories/files because those cannot be represented safely.

## Dependencies
- Depends on `cmExportCMakeConfigGenerator` for common CMake-format emission and `cmExportBuildFileGenerator` for build-tree export semantics.
- Uses `cmCryptoHash`, `cmGeneratedFileStream`, `cmGeneratorFileSet`, `cmOutputConverter`, and generator-expression context helpers.

## Integration points
- Used by `cmExportCommand` for standard build-tree `export()` output.
- Feeds auxiliary module include files into the same output directory under the configured C++ modules subdirectory.

## Risks
- Multi-config file-set evaluation is subtle and rejects some context-sensitive cases only for C++ modules, not for all file-set types.
- The side-file naming scheme must stay stable across incremental runs and append scenarios.

## Test/build signals
- Required CMake version is data-dependent, so version-header output is an important regression surface.
- Module-side-file generation and file-set handling are the highest-risk build/test areas in this file.
