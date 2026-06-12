# Research: sources/cmake/Source/cmExportCMakeConfigGenerator.cxx

## Purpose
Implements the common CMake-script export format shared by build-tree and install-tree config generators. It emits imported target declarations, target properties, dependency bootstrap code, file-set materialization, imported-file checks, and C++ module include glue.

## Important APIs/data structures
- `GenerateImportFile()` is the top-level wrapper around headers, cached main content, dependency calls, and footers.
- Property/text emitters: `GenerateInterfaceProperties`, `GenerateImportTargetCode`, `GenerateImportPropertyCode`, `GenerateImportedFileChecksCode`, `GenerateMissingTargetsCheckCode`.
- Dependency tracking uses `ExternalTargets` and export-set package-dependency metadata.
- `FileSetInformation` maps file-set types to minimum supported CMake versions.

## Control flow
- Generates policy/version guards first conceptually, but delays actual writing until the required minimum version is fully known.
- Emits imported target declarations, then target/property/file-set code through subclass-driven main-file generation.
- Optionally emits `find_dependency()` calls when exporting package dependencies from a named export set without append mode.
- Generates runtime checks for split or incomplete installations and emits fallback behavior for unsupported file-set types on older CMake versions.
- Tracks the maximum required CMake version dynamically via `SetRequiredCMakeVersion()`.

## Dependencies
- Uses `cmExportSet`, `cmGeneratorTarget`, `cmGeneratorFileSet`, `cmScriptGenerator`, `cmOutputConverter`, `cmFindPackageStack`, and version macros.
- Builds on `cmExportFileGenerator` for property collection and target rewriting.

## Integration points
- Base class for `cmExportBuildCMakeConfigGenerator` and `cmExportInstallCMakeConfigGenerator`.
- Consumes `ExternalTargets` collected during property rewriting to synthesize `find_dependency()` calls.

## Risks
- Version gating is spread across many feature-specific branches; missing a version bump would produce invalid exports for older consumers.
- Imported-file existence checks and partial-target inclusion guards are easy to regress because they are generated as script text rather than enforced structurally.

## Test/build signals
- Generated script headers, dependency blocks, file-set fallbacks, and missing-target checks are all strong snapshot-test surfaces.
- Dynamic version computation should be covered by feature-specific tests such as interface libraries, file sets, and package dependencies.
