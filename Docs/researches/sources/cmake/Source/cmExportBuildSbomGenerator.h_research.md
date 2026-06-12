# Research: sources/cmake/Source/cmExportBuildSbomGenerator.h

## Purpose
Declares the build-tree SBOM exporter.

## Important APIs/data structures
- Inherits from `cmExportBuildFileGenerator` and `cmExportSbomGenerator`.
- Constructor takes `cmSbomArguments`.
- Overrides `HandleMissingTarget`, `GenerateMainFile`, `GetCxxModulesDirectory`, `GetImportPrefixWithSlash`, `GetCxxModuleFile`, and `GenerateCxxModuleConfigInformation`.

## Control flow
- The interface advertises that SBOM output bypasses the generic per-config import-script model.
- Path-prefix and C++ module hooks are specialized away because SPDX emission does not consume the normal import-file machinery.

## Dependencies
- Depends on `cmExportSbomGenerator`, `cmSbomArguments`, and the common build exporter.
- Uses `cm::string_view` for import-prefix semantics.

## Integration points
- Selected by the `SBOM` special export mode in `cmExportCommand`.
- Reuses generic build-tree property harvesting while delegating SPDX schema details to the SBOM base class.

## Risks
- No-op missing-target behavior and empty module hooks are intentional simplifications that limit fidelity relative to script-based exporters.

## Test/build signals
- The declared overrides identify the SBOM-specific seams: namespace/prefix behavior, missing-target policy, and module omission.
