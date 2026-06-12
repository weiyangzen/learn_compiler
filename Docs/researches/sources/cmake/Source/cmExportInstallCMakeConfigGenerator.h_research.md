# Research: sources/cmake/Source/cmExportInstallCMakeConfigGenerator.h

## Purpose
Declares the install-tree native CMake export generator.

## Important APIs/data structures
- Inherits from `cmExportCMakeConfigGenerator` and `cmExportInstallFileGenerator`.
- Declares install-specific overrides for main-file generation, per-config target emission, import-prefix generation, config-file loading, cleanup, file-set paths, and C++ module support.

## Control flow
- The header makes the install-tree split explicit: one main file plus zero or more per-configuration import files.
- `GetConfigFileNameSeparator()` returns `'-'`, shaping the installed companion-file naming pattern.

## Dependencies
- Depends on install-export infrastructure and the shared CMake-config base.
- Uses generator target/file-set/export types in protected signatures.

## Integration points
- Used by install-export machinery for standard `install(EXPORT ...)` generation.
- The config-import glob API is consumed by installers or higher-level code that needs to know generated side files.

## Risks
- The many protected override points mean install-specific correctness depends on keeping this class aligned with both parent frameworks.
- Module support and file-set path logic are especially sensitive to changes in CMake’s packaging semantics.

## Test/build signals
- Main-file/prefix generation and per-config file naming are core behaviors to validate.
- The interface shows that install exports are more stateful than build exports, so integration tests are essential.
