# Research: sources/cmake/Source/cmExportInstallSbomGenerator.cxx

## Purpose
Implements install-tree SBOM export generation in SPDX form, with optional per-configuration SBOM companion files and install-prefix-aware path encoding via `@prefix@`.

## Important APIs/data structures
- `GenerateMainFile()` builds the primary SBOM document from install-interface properties.
- `GenerateImportTargetsConfig()` builds config-specific SBOM documents.
- `GenerateImportPrefix()` computes the logical installed package path.
- `GetFileSetDirectory()` resolves install file-set destinations for SBOM property generation.

## Control flow
- Collects install export targets, builds the SPDX graph, gathers one `TargetProperties` entry per target, then performs a second pass to materialize relationships/properties.
- Config-specific generation adds imported binary-location properties where applicable before re-running the same property-emission pipeline.
- Missing-target handling and interface-dir validation are intentionally disabled here.
- Absolute destinations outside the install prefix are rejected for the top-level SBOM destination path.

## Dependencies
- Depends on `cmExportInstallFileGenerator` for install export traversal and location-property collection.
- Depends on `cmExportSbomGenerator` for SPDX document construction and serialization.
- Uses `cmSbomArguments`, `cmSbomObject`, and `cmSpdx`.

## Integration points
- Install-tree SBOM counterpart to `cmExportBuildSbomGenerator`.
- Uses `@prefix@/` as its import-prefix string, matching the package-info/SBOM text format instead of CMake-script conventions.

## Risks
- No-op missing-target handling and unconditional success from `CheckInterfaceDirs()` make the SBOM exporter less strict than native package exports.
- C++ module hooks are empty, so SBOM output currently ignores module side-file concepts.

## Test/build signals
- Experimental SBOM scenarios should verify both main and per-config document generation.
- Destination-prefix validation and property harvesting from installed targets are the most important behavior seams.
