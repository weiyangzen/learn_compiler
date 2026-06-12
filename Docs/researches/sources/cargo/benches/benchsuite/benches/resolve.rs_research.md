# Research: sources/cargo/benches/benchsuite/benches/resolve.rs

## Purpose
This benchmark measures Cargo dependency resolution performance, both the end-to-end workspace resolution path and the isolated feature resolver phase, across captured real-world workspaces.

## Important APIs/Data Structures
- `ResolveInfo` caches a `Workspace`, requested compile kinds, `RustcTargetData`, CLI feature settings, package specs, target forcing flags, and a prior `WorkspaceResolve`.
- Uses Cargo resolver APIs: `resolve_ws_with_opts`, `FeatureResolver::resolve`, `FeatureOpts`, `ResolveBehavior`, `CliFeatures`, and `WorkspaceResolve`.
- Uses the `fixtures!` macro from `benchsuite` to prepare workspaces and Cargo contexts.

## Control Flow
- `do_resolve` performs one warm-up resolution to populate downloads and cache all resolver inputs.
- `resolve_ws` lazily initializes `ResolveInfo` per workspace and repeatedly benchmarks `resolve_ws_with_opts`.
- `feature_resolver` reuses the cached warm-up data and benchmarks just `FeatureResolver::resolve`.
- Lazy initialization is intentional so Criterion filters can skip expensive setup for non-selected workspaces.

## Dependencies
- Depends on the fixture library to clone an index snapshot and unpack workspace archives.
- Depends on multiple deep Cargo internals: workspace loading, target data, package selection, and feature resolution.
- Uses Criterion for grouped measurements.

## Integration Points
- Provides a benchmark harness around one of Cargo's most performance-sensitive operations.
- Shares the same workspace corpus and temporary Cargo home layout as the other benchsuite benchmarks.

## Risks
- Benchmark fidelity depends on captured workspaces remaining representative and structurally valid.
- Resolution behavior can change when Cargo internals evolve, which may invalidate historical comparisons across benchmark runs.
- Panics on any resolver failure, so it doubles as a fragile smoke signal for the selected fixture corpus.

## Test/Build Signals
- Main CI only compile-checks and lightly exercises the bench target.
- Repeated benchmark output over time is the real signal for resolver regressions, not pass/fail logic in the file itself.
