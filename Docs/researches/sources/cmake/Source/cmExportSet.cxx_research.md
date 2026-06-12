# Research: sources/cmake/Source/cmExportSet.cxx

## Purpose
Implements the container object that groups targets belonging to the same export set, along with related installation and package-dependency metadata.

## Important APIs/Data Structures
- `cmExportSet::Compute` resolves `cmTargetExport` entries to actual generator targets and validates interface file-set coverage.
- `GetPackageDependencyForSetup` lazily assigns stable dependency indexes.
- `AddTargetExport`, `AddInstallation`, and `SetXcFrameworkLocation` mutate export-set contents.
- `cmExportSetMap::operator[]` creates named export sets on demand because `cmExportSet` has no default constructor.

## Control Flow
Most work happens in `Compute`. The method iterates stored `TargetExports`, resolves each target through the `cmLocalGenerator`, then checks that every interface file set reported by the target also has a corresponding file-set generator recorded in the export entry. Failure emits a fatal error and aborts the export-set computation. Other methods are simple mutators used while parsing/installing/exporting targets.

## Dependencies
- `cmTargetExport` for stored target-export descriptors.
- `cmGeneratorTarget`, `cmTarget`, and `cmLocalGenerator` for target resolution.
- `cmMessageType` and `cmStringAlgorithms` for diagnostics.

## Integration Points
`cmExportSet` is shared state used by install/export generators higher in the export subsystem. It also carries package-dependency ordering information and per-target XCFramework locations that later export writers can consume.

## Risks
- `Compute` assumes `FindGeneratorTargetToUse` succeeds; missing targets would surface as broader export-configuration failures.
- Interface file sets must be explicitly exported; otherwise generation stops with a fatal error.
- Dependency indices are assigned in first-seen order, so caller ordering affects stable output when package dependencies are serialized later.

## Test/Build Signals
Strong validation signals are export-set tests that cover interface file sets, target resolution failures, repeated package-dependency setup, and XCFramework location propagation. Build-wise this file is small but central to export-set integrity.
