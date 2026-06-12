# Research: sources/cmake/Source/cmExportInstallFileGenerator.h

## Purpose
Declares the common install-tree export framework.

## Important APIs/data structures
- Exposes generated-file maps for config import files and C++ module side files.
- Declares install-specific overrides for export target typing, export-name lookup, prefix rewriting, import-location emission, missing-target handling, diagnostics, export-info lookup, and interface-path validation.
- Holds `cmInstallExportGenerator* IEGen` plus maps tracking generated output files.

## Control flow
- The header defines the contract for exporters that generate one main installed export plus optional per-config companions.
- It also separates generic export-property harvesting from install-specific preprocessing and path validation.

## Dependencies
- Depends on `cmInstallExportGenerator`, `cmGeneratorExpression`, diagnostics, state types, and `cm::string_view`.
- Uses forward declarations for most heavy target/install classes.

## Integration points
- Base class for install-tree CMake-config, Android.mk, package-info, and SBOM generators.
- `GetConfigImportFileGlob()` is a required subclass API because each format chooses its own sidecar naming pattern.

## Risks
- Many helpers are stateful and rely on `IEGen` being valid for the generator’s full lifetime.
- The public accessors expose generated side-file maps that other code may depend on for installation or cleanup.

## Test/build signals
- The header identifies the install-export seams most likely to need integration testing: config-file naming, path rewriting, and C++ module side-file bookkeeping.
