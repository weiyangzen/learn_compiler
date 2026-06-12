# Research: sources/cargo/Cargo.lock

## Purpose
This lockfile pins the exact dependency resolution for the Cargo workspace. It makes CI, release, and local builds reproducible by recording concrete crate versions and transitive dependency edges.

## Important APIs/Data Structures
- Lockfile format version is `4`.
- The file contains `[[package]]` records with `name`, `version`, optional `source`, `checksum`, and `dependencies`.
- In this snapshot there are 578 package entries, including local workspace members such as `cargo 0.98.0`, `build-rs 0.3.5`, `build-rs-test-lib 0.0.0`, `benchsuite 0.0.0`, and `capture 0.1.0`.
- Relevant subset entries show `build-rs` depending on `unicode-ident`, `capture` depending on `cargo_metadata`, `flate2`, `tar`, and `toml`, and `benchsuite` depending on `cargo`, `cargo-util`, `cargo-util-terminal`, `criterion`, `flate2`, `rand`, `tar`, and `url`.

## Control Flow
- Cargo reads this file during `--locked` builds and updates it during dependency resolution changes.
- CI jobs such as `lockfile` and `audit` use it to verify freshness and run policy checks.
- Workspace crates resolve their transitive trees through the versions recorded here rather than floating on latest registry state.

## Dependencies
- Depends on the workspace manifests that produced it, especially the root `Cargo.toml`.
- Captures both registry crates and local path packages.
- Includes low-level support crates surfaced in this subset, such as `criterion 0.8.2`, `flate2 1.1.9`, `tar 0.4.45`, `cargo_metadata 0.23.1`, and `unicode-ident 1.0.24`.

## Integration Points
- Central input to CI reproducibility, security audit checks, and release validation.
- Reflects the dependency surfaces used by benchmark tooling and the `build-rs` helper crate in this subset.

## Risks
- Manual editing is discouraged and can desynchronize checksums or dependency edges from manifests.
- Stale lockfiles can hide that a manifest change has not been fully resolved and committed.
- The file is large, so review quality is lower unless tooling highlights only changed package blocks.

## Test/Build Signals
- `cargo update -p cargo --locked` in CI is the explicit freshness check.
- The audit workflow also treats this file as a trigger and scans it with `cargo-deny`.
