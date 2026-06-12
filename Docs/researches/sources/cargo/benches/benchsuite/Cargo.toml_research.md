# Research: sources/cargo/benches/benchsuite/Cargo.toml

## Purpose
This manifest defines the `benchsuite` crate, Cargo's internal benchmark harness for performance measurements against real workspace snapshots and selected Cargo subsystems.

## Important APIs/Data Structures
- Package metadata marks the crate as unpublished benchmark infrastructure.
- Runtime dependencies include `cargo`, `cargo-util`, `cargo-util-terminal`, `flate2`, `rand`, `tar`, and `url`.
- `criterion` is the sole `dev-dependency`, indicating benchmark entry points use Criterion's custom harness.
- Three explicit `[[bench]]` targets are registered: `resolve`, `workspace_initialization`, and `global_cache_tracker`.

## Control Flow
- Cargo discovers the crate as a workspace member through the root manifest.
- Benchmark builds compile the library and each listed bench target with `harness = false`, handing control to Criterion's generated `main`.
- The library exists to set up reusable fixtures consumed by the bench binaries.

## Dependencies
- Depends directly on the main `cargo` crate, so benchmarks execute real Cargo logic instead of isolated micro-implementations.
- Compression and archive crates support unpacking captured workspaces.
- URL support is used to point Cargo at a local crates.io index snapshot.

## Integration Points
- Referenced by `main.yml`, which smoke-tests the crate with `cargo test -p benchsuite --all-targets -- cargo`.
- Coordinates with `src/lib.rs` and the workspace archives in the adjacent `workspaces` directory.

## Risks
- Because it depends on the full `cargo` crate, compilation cost is high and benchmark drift can follow core Cargo changes.
- Benchmarks are not published APIs, so manifest changes can silently invalidate local benchmarking instructions if CI only smoke-tests one path.

## Test/Build Signals
- CI only verifies that bench targets compile and a filtered test path runs; it does not run full benchmark suites in automation.
- Workspace lints apply, so manifest and code must satisfy shared lint policy.
