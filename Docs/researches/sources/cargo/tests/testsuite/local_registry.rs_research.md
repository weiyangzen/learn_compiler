# Research: sources/cargo/tests/testsuite/local_registry.rs

## Purpose
This file tests Cargo's `local-registry` source replacement support. It checks happy-path builds, missing packages, yanked-package lockfile behavior, multiple versions and names, interdependent crates, path-dependency rewriting inside published packages, invalid source directories, checksum mismatches after source replacement, and the case where `source.crates-io.registry` is omitted.

## Important APIs and Data Structures
`setup()` writes a root `.cargo/config.toml` that replaces `crates-io` with a local registry directory. Test fixtures use `Package::new(...).local(true).publish()` to populate that directory and `registry_path()` to mutate the on-disk index. Assertions use `project()`, `basic_manifest`, `str!`, and the `t!` helper for filesystem operations.

## Control Flow
The suite starts with a canonical build/test against a local registry and then branches into failure modes and update semantics. It proves that missing crates show a replaced-source location, lockfiles can continue using yanked entries, `cargo update` picks newer local versions, and inter-package path references are rewritten correctly when crates are published to the local registry. Later tests intentionally point source replacement at a nonexistent directory or swap from remote registry content to a different local checksum to confirm Cargo refuses corrupted source substitution.

## Dependencies
This file depends on the testsuite prelude, `std::fs`, `cargo_test_support::paths`, registry helpers, and filesystem helper macro `t!`. The semantics under test also rely on Cargo's source replacement, checksum verification, local registry layout, and lockfile handling code.

## Integration Points
The suite covers the intersection of configuration loading, source replacement, registry index lookup, archive unpacking, checksum validation, and lockfile reuse. It also exercises how published package metadata is normalized when path dependencies are converted into registry dependencies.

## Risks
Local registry tests are sensitive to layout conventions on disk and to checksum policy. A refactor in how local registries are indexed, or in how replacement sources are labeled in errors, will change many snapshots. The checksum-mismatch test is also security-relevant: loosening that behavior would be a real regression, not just a snapshot drift.

## Test/Build Signals
Positive signals include `UNPACKING`, `COMPILING`, and `FINISHED` lines against `[ROOT]/registry`; negative signals include explicit replaced-source errors and checksum-change failures. Repeated successful builds also confirm caching/freshness behavior for local-registry dependencies.
