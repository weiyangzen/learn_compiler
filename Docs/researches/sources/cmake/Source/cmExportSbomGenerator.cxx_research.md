# Research: sources/cmake/Source/cmExportSbomGenerator.cxx

## Purpose
Implements SBOM export for CMake targets, currently focused on SPDX 3.0 JSON output. It transforms exported targets and their dependency edges into SPDX documents, packages, and relationships.

## Important APIs/Data Structures
- `GenerateImportFile` delegates to inherited main-file generation.
- `WriteSbom` serializes a `cmSbomDocument` using `cmSpdxSerializer`.
- `GenerateCreationInfo`, `GenerateSbom`, and `GenerateImportTarget` build SPDX objects for the document and each target.
- `GenerateLinkProperties` and `GenerateProperties` derive `DEPENDS_ON` relationships from link properties.
- `PopulateLinkLibrariesProperty` preprocesses selected link properties before export.
- `NoteLinkedTarget`, `LinkTargets`, and `Requirements` preserve package/component provenance for linked artifacts.

## Control Flow
Generation begins with superclass orchestration and ends in `WriteSbom`, which currently emits only SPDX 3.0 JSON. Each exported target becomes a `cmSpdxPackage` with a purpose derived from target type. Link properties are scanned twice (`LINK_LIBRARIES` and `INTERFACE_LINK_LIBRARIES`), generator expressions are filtered, and dependencies are split into internal artifacts, runtime/build requirements, and unresolved external names. Imported targets are resolved either from `find_package` stack metadata or from `EXPORT_FIND_PACKAGE_NAME`, then recorded in `Requirements` for later package annotation.

## Dependencies
- SPDX model and serializer types: `cmSbomObject`, `cmSpdx`, `cmSpdxSerializer`.
- `cmSbomArguments` for user-facing export options.
- `cmGeneratorExpression`, `cmGeneratorTarget`, `cmFindPackageStack`, and `cmTarget`.
- `cmSystemTools` for timestamp emission.

## Integration Points
This file sits beside the standard export-file generator path but emits SBOM documents instead of CMake import code or CPS JSON. It reuses target discovery, export-set membership, and linked-target resolution from the broader export subsystem, and it folds `find_package` metadata into SPDX package descriptions.

## Risks
- `WriteSbom` supports only `SPDX_3_0_JSON`; other formats silently do nothing.
- `AddPackageInformation` constructs an `externalRef` object but does not attach it to the artifact, so build-system reference metadata appears incomplete.
- Imported target namespace handling is looser than the CPS generator, which can preserve more dependencies but may also normalize ambiguous component naming.
- Relationship IDs (`urn:Static#Relationship`, etc.) are generic labels reused per generation phase rather than per-edge identifiers, so uniqueness assumptions depend on SPDX model behavior elsewhere.

## Test/Build Signals
Compilation covers the SBOM/SPDX subsystem and export-generator integration. High-value tests would check SPDX document shape, target-purpose mapping, imported-package annotation, internal vs external dependency graph edges, and behavior when no SBOM format is selected.
