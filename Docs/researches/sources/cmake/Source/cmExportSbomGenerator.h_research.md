# Research: sources/cmake/Source/cmExportSbomGenerator.h

## Purpose
Declares the SBOM-focused export generator that converts exported CMake targets into SPDX-oriented document structures instead of CMake import scripts.

## Important APIs/Data Structures
- Inherits virtually from `cmExportFileGenerator`.
- `TargetProperties` pairs a generated SPDX package pointer with its source target and captured properties.
- `WriteSbom`, `GenerateCreationInfo`, `GenerateSbom`, and `GenerateImportTarget` define the document/package construction surface.
- `GenerateProperties` and `GenerateLinkProperties` describe dependency extraction hooks.
- `PopulateLinkLibrariesProperty` preprocesses raw target properties.
- `LinkInfo`, `LinkTargets`, and `Requirements` record dependency provenance.

## Control Flow
Concrete subclasses or shared superclass logic drive `GenerateImportFile`, then use the declared helpers to build a document, create per-target SPDX packages, and derive relationships. Dependency bookkeeping is filled by `NoteLinkedTarget` as linked targets are discovered during export traversal.

## Dependencies
- `cmExportFileGenerator` core behavior.
- `cmFindPackageStack` for imported-package metadata.
- `cmGeneratorExpression` preprocessing support.
- `cmSbomArguments` and forward declarations for SPDX/SBOM structs.

## Integration Points
The class bridges the standard export subsystem with the SBOM model layer. It is the shared stateful core used by SBOM build/install exporters and reuses normal export target enumeration while swapping out the final serialization target.

## Risks
- The header exposes several mutable maps used across generation phases, so lifecycle assumptions matter.
- Property handling is intentionally narrow and link-centric; callers expecting full interface-property export need additional logic elsewhere.
- As with other virtual export-generator layers, correctness depends on superclass ordering of property collection, linked-target notification, and final serialization.

## Test/Build Signals
Header-level build signals are mainly ABI and include correctness across the export and SPDX layers. Useful tests should instantiate the generator through concrete subclasses and verify target-property collection and linked-target resolution behavior.
