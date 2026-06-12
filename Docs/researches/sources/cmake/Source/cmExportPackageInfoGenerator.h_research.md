# Research: sources/cmake/Source/cmExportPackageInfoGenerator.h

## Purpose
Declares the shared CPS package export generator used by both build-tree and install-tree package-info exporters. The header defines the abstraction boundary, stored package state, and helper surface that subclasses consume during export generation.

## Important APIs/Data Structures
- Inherits virtually from `cmExportFileGenerator`.
- Exposes `GenerateImportFile`, `GetImportPrefixWithSlash`, and CPS-specific C++ module overrides.
- Defines `ImportPropertyMap` as the working property container for interface/config export.
- Declares helpers such as `GeneratePackageInfo`, `GenerateImportTarget`, `GeneratePackageRequires`, `GenerateInterfaceProperties`, and `GenerateInterfaceConfigProperties`.
- Stores package arguments in immutable members like `PackageName`, `PackageVersion`, `DefaultTargets`, and `DefaultConfigurations`.
- Tracks dependency resolution in `LinkTargets` and `Requirements`.

## Control Flow
Subclasses construct the generator with `cmPackageInfoArguments`, then use inherited export-file generation flow to call back into the protected helpers declared here. `CheckPackage` composes private validation steps, interface-property helpers populate JSON fragments, and `NoteLinkedTarget` accumulates dependency state while the superclass walks linked targets.

## Dependencies
- `cmExportFileGenerator` for the core export workflow.
- `cmFindPackageStack` and `cmStateTypes` for package and target metadata.
- Forward declarations for `Json::Value`, `cmGeneratorTarget`, and `cmPackageInfoArguments`.

## Integration Points
The class is intentionally a mid-layer: concrete build/install exporters provide path-specific behavior, while this header centralizes CPS semantics and dependency bookkeeping shared by both. The override set also adapts C++ module export behavior to CPS conventions instead of the generic `CxxModuleFile` mechanism.

## Risks
- The class holds mutable dependency state (`LinkTargets`, `Requirements`) across generation steps, so callers must respect single-use generator lifetimes.
- The header documents CPS-specific module behavior by returning empty generic module-file paths; downstream code must not assume normal `cmExportFileGenerator` module hooks apply.
- Validation helpers are private/protected rather than externally reusable, which concentrates correctness on the export flow ordering.

## Test/Build Signals
Compilation of this header exercises inheritance and forward-declaration hygiene across the export subsystem. Good coverage would include subclass construction, package validation paths, and C++ module export behavior through concrete build/install package-info generators.
