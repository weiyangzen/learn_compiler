# Research: sources/cargo/benches/benchsuite/benches/workspace_initialization.rs

## Purpose
This benchmark isolates the cost of constructing a Cargo `Workspace` from a captured `Cargo.toml`, separate from dependency resolution and compilation.

## Important APIs/Data Structures
- Uses `Workspace::new` as the measured API.
- Consumes fixture workspace roots and contexts produced by `benchsuite::fixtures`.
- Criterion groups results under `workspace_initialization`.

## Control Flow
- The benchmark creates the shared fixture set up front.
- For each captured workspace, it builds a `GlobalContext` once and registers a benchmark function keyed by workspace name.
- Each iteration constructs a fresh `Workspace` from the root manifest path and unwraps on success.

## Dependencies
- Depends on the benchsuite fixture library for unpacked workspace skeletons and local Cargo configuration.
- Depends on the main Cargo crate's workspace loader.

## Integration Points
- Serves as the lowest-cost benchmark in the suite for measuring metadata and manifest-loading overhead.
- Shares the same real-workspace corpus as the resolver benchmark, making comparisons between initialization and full resolution meaningful.

## Risks
- Panics if any fixture stops parsing as a valid workspace.
- The benchmark collapses all initialization sub-steps into one number, so regressions need deeper profiling elsewhere for diagnosis.

## Test/Build Signals
- CI benchmark smoke coverage ensures the target compiles.
- Local benchmark output can highlight manifest-loading regressions independently of resolver performance.
