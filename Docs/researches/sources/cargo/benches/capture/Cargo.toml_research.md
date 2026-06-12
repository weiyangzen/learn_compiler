# Research: sources/cargo/benches/capture/Cargo.toml

## Purpose
This manifest defines the `capture` utility crate used to record reduced workspace skeletons for Cargo benchmarking. It is an unpublished internal tool rather than a shipped component.

## Important APIs/Data Structures
- Package metadata names the crate `capture` at version `0.1.0`.
- Dependencies are narrow and task-specific: `cargo_metadata`, `flate2`, `tar`, and `toml`.
- Shared workspace lints apply.

## Control Flow
- Cargo builds this crate as part of the workspace.
- The binary uses `cargo_metadata` to enumerate local workspace members and `toml` plus archive crates to emit benchmark fixture archives.

## Dependencies
- `cargo_metadata` supplies canonical package and manifest discovery without linking to Cargo internals.
- `flate2` and `tar` package captured workspaces into deterministic `.tgz` archives.
- `toml` is used to scrub manifests down to the information needed for benchmarks.

## Integration Points
- `main.yml` explicitly checks this crate with `cargo check -p capture`.
- The output archives are later consumed by `benchsuite`.

## Risks
- Minimal dependency set keeps the tool focused, but any incompatibility in `cargo_metadata` output or TOML serialization can change archive shape.
- Because the crate is unpublished, compatibility discipline is driven by internal benchmark needs rather than external consumers.

## Test/Build Signals
- CI compile-check is the primary automated signal in this subset.
- Shared workspace lints and the workspace lockfile pin its dependency behavior.
