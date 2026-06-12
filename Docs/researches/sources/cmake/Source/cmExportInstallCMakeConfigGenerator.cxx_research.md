# Research: sources/cmake/Source/cmExportInstallCMakeConfigGenerator.cxx

## Purpose
Implements install-tree native CMake package-config export generation, including relocatable import-prefix computation, per-configuration companion files, imported-file existence checks, file sets, and C++ module include glue.

## Important APIs/data structures
- `GenerateMainFile()` orchestrates the installed export file.
- `GenerateImportPrefix()`, `LoadConfigFiles()`, and `CleanupTemporaryVariables()` manage `_IMPORT_PREFIX` lifecycle.
- `GenerateImportTargetsConfig()` writes per-config imported properties plus file checks.
- `GetFileSetDirectories()`, `GetFileSetFiles()`, and module helpers adapt file sets to install destinations.

## Control flow
- Collects all exported install targets, emits expected-target guards, and computes `_IMPORT_PREFIX` either from the configured install prefix or relative to the current file.
- Emits imported targets and install-interface properties in the main file, then includes all per-config companion files via globbing.
- Generates main-file module includes and per-config module-target include files when needed.
- For each enabled configuration, writes a separate import file and records its path for installation bookkeeping.
- Handles Linux `/usr move` symlink cases when reconstructing the prefix.

## Dependencies
- Depends on `cmExportInstallFileGenerator` for install-tree property and location harvesting.
- Depends on `cmExportCMakeConfigGenerator` for common CMake-script emission.
- Uses `cmInstallExportGenerator`, `cmInstallFileSetGenerator`, and `cmGeneratedFileStream`.

## Integration points
- Concrete install-tree counterpart to `cmExportBuildCMakeConfigGenerator`.
- Supplies config-file glob patterns and generated-file lists back to the install-export machinery.

## Risks
- Prefix reconstruction is subtle and platform-sensitive.
- Per-config glob loading means consumers may pick up unexpected extra files if naming conventions drift.
- Context-sensitive file-set destinations are selectively supported and rejected depending on type and config layout.

## Test/build signals
- Relocatability, per-config file generation, imported-file checks, and C++ module side-file generation are the main regression surfaces.
- The dynamic required-CMake-version bumps triggered by interface features should be covered in installed-package tests.
