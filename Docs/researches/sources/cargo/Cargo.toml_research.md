# Research: sources/cargo/Cargo.toml

## Purpose
This is the top-level workspace manifest for Cargo and also the package manifest for the `cargo` crate itself. It defines workspace membership, shared dependency versions, lint policy, feature flags, target-specific dependencies, binaries, and build dependencies.

## Important APIs/Data Structures
- `[workspace]` uses resolver `2`, includes `crates/*`, `credential/*`, `benches/benchsuite`, and `benches/capture`, and excludes `target/`.
- `[workspace.package]` centralizes edition `2024`, shared licensing, repository, and workspace MSRV `1.93`.
- `[workspace.dependencies]` is the authoritative version table for the repo, including path dependencies like `build-rs`, `cargo-util`, and `cargo-test-support`.
- `[workspace.lints.*]` sets shared Rust, rustdoc, and Clippy policy.
- `[package]` defines the published `cargo` crate at version `0.98.0` with crate library path `src/cargo/lib.rs`.
- `[dependencies]`, target-specific dependency tables, `[dev-dependencies]`, `[build-dependencies]`, `[[bin]]`, and `[features]` complete the main package contract.

## Control Flow
- Cargo reads workspace settings first to discover members and shared dependency declarations.
- The `cargo` package inherits edition and license values from workspace metadata, then resolves an extensive dependency set including Unix/Linux/macOS/Windows specializations.
- Feature selection controls transport and vendoring behavior, with `http-transport-curl` as the default and `http-transport-reqwest` as the alternative library mode.
- Build scripts for the root crate consume `[build-dependencies]` `flate2` and `tar`, matching the repo's `build.rs`.

## Dependencies
- Internal path dependencies include `build-rs`, multiple credential crates, `cargo-platform`, `cargo-util*`, `crates-io`, and `rustfix`.
- External dependencies span CLI, network, git, compression, serialization, tracing, and platform bindings.
- Target-specific sections wire in `libc`, Linux keyring support, macOS keychain support, Windows credential support, and optional OpenSSL vendoring outside Windows.

## Integration Points
- Serves as the source of truth for the lockfile and for most CI jobs in `main.yml`.
- Declares the benchmark crates in the workspace, which is why benchmark smoke checks can use normal workspace commands.
- The shared lint configuration aligns with `clippy.toml`, which adds method and type disallow lists.

## Risks
- This manifest mixes workspace governance and the main crate's package definition, so changes can have repo-wide blast radius.
- Conditional dependency surfaces are platform-sensitive and easy to misconfigure without cross-platform CI coverage.
- The feature comment states exactly one HTTP transport feature must be enabled for library use; accidental feature combinations could create unsupported states.

## Test/Build Signals
- The main CI workflow exercises formatting, Clippy, MSRV, docs, unit tests, and platform matrices against this manifest.
- `cargo update -p cargo --locked` is the lockfile freshness signal derived from this file.
