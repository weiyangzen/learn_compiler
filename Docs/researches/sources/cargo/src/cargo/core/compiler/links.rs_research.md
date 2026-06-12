# Research: sources/cargo/src/cargo/core/compiler/links.rs

## Purpose
This file performs a legacy validation pass for the manifest `package.links` field. Its job is to catch cases where multiple packages in the unit graph claim the same native library name, which Cargo treats as an error because a native library may only be linked once.

## Important APIs and Data Structures
The file exposes a single API, `validate_links(resolve: &Resolve, unit_graph: &UnitGraph) -> CargoResult<()>`. Internally it uses a `HashSet<PackageId>` to avoid validating the same package more than once and a `HashMap<String, PackageId>` to detect collisions by `links` name.

## Control Flow
`validate_links` collects all units from the unit graph, sorts them for deterministic behavior, then iterates through them. For each package it skips already-validated package IDs, ignores manifests without a `links` field, and otherwise checks whether that `links` string was already claimed by another package. On conflict it asks `Resolve` for both packages’ paths back to the root and formats a detailed error that explains both dependency paths. If there is no conflict, it records the links name and continues.

## Dependencies
The function depends on `UnitGraph` from the compiler planner, `Resolve` for top-level dependency path reconstruction, `describe_path` for human-readable path formatting, and `PackageId` plus standard hash collections for collision tracking.

## Integration Points
This validator is a backstop around resolution/build planning. The comments note that modern links validation usually happens in the resolver, but this pass still exists because older crates in the index may not have complete `links` metadata in the registry index.

## Risks
Because it is explicitly described as the “old” validator, it can drift from the resolver’s main logic or become redundant over time. It validates at the package level rather than per-unit level, which is correct for `links` but means unit-graph oddities are intentionally collapsed. Any stale or incomplete registry metadata is the reason this code still exists, so removing it too early would regress error detection for older crates.

## Test and Build Signals
There are no inline tests. The code sorts units “primarily to make testing easier,” which is a signal that deterministic error ordering is expected by higher-level tests. At runtime, the signal is an immediate build-planning error that includes both dependency paths leading to the conflicting native library.
