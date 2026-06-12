# Research: sources/cmake/Source/cmExportSet.h

## Purpose
Declares the export-set model used to group targets installed or exported under a common `EXPORT` name and to carry related dependency metadata.

## Important APIs/Data Structures
- `cmExportSet` stores `TargetExports`, `Installations`, `PackageDependencies`, and `NextPackageDependencyIndex`.
- `PackageDependencyExportEnabled` expresses auto/on/off export policy.
- `PackageDependency` stores enablement, extra arguments, and index bookkeeping.
- Public APIs include `Compute`, `AddTargetExport`, `AddInstallation`, `SetXcFrameworkLocation`, `GetPackageDependencyForSetup`, and simple accessors.
- `cmExportSetMap` extends `std::map<std::string, cmExportSet>` with a constructor-aware `operator[]`.

## Control Flow
The header describes a mostly data-centric object. Callers populate target exports and installations incrementally, then invoke `Compute` before downstream generators serialize the set. Package dependency configuration is gathered lazily through `GetPackageDependencyForSetup`.

## Dependencies
- Standard containers plus `cm::optional`.
- Forward declarations for `cmInstallExportGenerator`, `cmLocalGenerator`, and `cmTargetExport`.

## Integration Points
This type is consumed throughout CMake’s export/install pipeline. Export writers query target exports and package dependencies from here, while install generators register themselves through `AddInstallation`.

## Risks
- Because this is a mutable shared container, correctness depends on callers completing setup before generation starts.
- The absence of a default constructor is intentional; bypassing `cmExportSetMap::operator[]` would complicate map usage.
- Package-dependency index fields imply ordering semantics that downstream writers may rely on for deterministic output.

## Test/Build Signals
Header compilation verifies ownership semantics (`unique_ptr`, deleted copy operations) and dependency declarations. Runtime tests should cover export-set creation, map insertion, package-dependency ordering, and visibility of registered installations/targets.
