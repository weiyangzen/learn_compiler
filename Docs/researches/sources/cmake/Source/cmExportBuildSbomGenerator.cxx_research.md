# Research: sources/cmake/Source/cmExportBuildSbomGenerator.cxx

## Purpose
Implements build-tree SBOM export generation in SPDX-oriented form.

## Important APIs/data structures
- `cmSbomDocument`, `cmSpdxCreationInfo`, and `cmSpdxDocument` form the generated SPDX graph.
- `TargetProperties` entries pair an SPDX root element with a target pointer and harvested interface properties.
- `GenerateMainFile()` builds the document and `WriteSbom()` serializes it.

## Control flow
- Collects exports, initializes the SPDX graph, inserts creation-info and package/document nodes, then gathers one `TargetProperties` record per exported target.
- For each target it harvests interface properties, interface link libraries, and general link-library properties in build context.
- A second pass calls `GenerateProperties()` so cross-target relationships can be resolved with the full target set available.

## Dependencies
- Depends on `cmExportBuildFileGenerator` for build-tree export discovery.
- Depends on `cmExportSbomGenerator` for SPDX object creation and serialization.
- Uses `cmSbomArguments`, `cmSbomObject`, and `cmSpdx`.

## Integration points
- Enabled only through the `SBOM` path in `cmExportCommand`, gated by the `GenerateSbom` experimental feature.
- Deliberately ignores missing-target rewriting by overriding `HandleMissingTarget()` as a no-op.

## Risks
- Missing-target silence can mask unresolved link references in SBOM output.
- C++ module hooks are stubbed out, so module-specific SBOM coverage is incomplete in this implementation.

## Test/build signals
- Graph construction is deterministic enough for fixture-based verification.
- Experimental-feature gating and omission of C++ module metadata are important behavior boundaries to test.
