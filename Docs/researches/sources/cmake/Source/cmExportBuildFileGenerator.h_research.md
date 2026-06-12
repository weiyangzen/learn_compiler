# Research: sources/cmake/Source/cmExportBuildFileGenerator.h

## Purpose
Declares the common build-tree export framework used by several concrete output-format generators.

## Important APIs/data structures
- `TargetExport` records a target name plus optional XCFramework location metadata.
- Public mutators configure target lists, export sets, C++ modules directory, and the current local generator.
- Protected overrides expose build-tree-specific handling for target type, missing targets, diagnostics, import locations, and interface-property harvesting.

## Control flow
- The header defines the contract for converting either an explicit target list or an export set into a resolved `Exports` list.
- It also advertises the hand-off points used by concrete subclasses to generate their chosen output format after common build-tree bookkeeping.

## Dependencies
- Builds on `cmExportFileGenerator` and uses diagnostics, state types, and `cmext::append`.
- Forward declarations keep most heavyweight target/export classes out of the header body.

## Integration points
- Shared base for `cmExportBuildCMakeConfigGenerator`, `cmExportBuildAndroidMKGenerator`, `cmExportBuildPackageInfoGenerator`, and `cmExportBuildSbomGenerator`.
- Interacts with `cmGlobalGenerator` through `FindExportInfo` and with `cmExportSet` when exporting named sets instead of ad hoc targets.

## Risks
- The class mixes explicit target-list mode and export-set mode, so callers must configure it consistently.
- Multiple inherited subclasses rely on the same mutable state fields, which raises sensitivity to initialization order and append semantics.

## Test/build signals
- The interface shows the critical behavior seams: target collection, missing-target policy, and build-interface property export.
- Header stability matters because many concrete exporters inherit from it alongside another format-specific base.
