# Research: sources/cargo/tests/testsuite/cargo_add/lockfile_updated/in/Cargo.lock

## Purpose

This lockfile is a fixture for the `cargo_add/lockfile_updated` scenario. It freezes the resolved package graph so the surrounding test can check whether Cargo preserves the lockfile unchanged, updates it, or errors under `--locked` style constraints.

## Important APIs/Data Structures

- `version = 4` declares the lockfile format Cargo should read.
- `[[package]]` entries capture the resolved graph for `cargo-list-test-fixture`, `unrelateed-crate`.
- Each package record may include source, checksum, and dependency edge lists that Cargo compares during resolution.

## Control Flow

- Cargo loads the lockfile after reading the manifest to determine whether the existing resolution already satisfies the requested dependency change.
- If the scenario allows mutation, Cargo may rewrite package entries or checksums; otherwise the test expects exact textual or semantic preservation.

## Dependencies

- Cargo's lockfile parser and resolver are the direct consumers.
- The lockfile works together with `sources/cargo/tests/testsuite/cargo_add/lockfile_updated/in/Cargo.toml`, `sources/cargo/tests/testsuite/cargo_add/lockfile_updated/in/src/lib.rs`, `sources/cargo/tests/testsuite/cargo_add/lockfile_updated/mod.rs` from the same fixture.

## Integration Points

- The sibling `cargo_add/lockfile_updated` Rust harness uses this file as on-disk state before invoking `cargo add` or another command under test.
- Registry package names and checksums tie the fixture to the dummy registry data configured by the testsuite.

## Risks

- Lockfiles are sensitive to format-version bumps and dependency ordering changes.
- A stale checksum or package version will fail for reasons unrelated to the behavior the scenario intends to isolate.

## Test/Build Signals

- The file declares 2 package entries, which is small enough for exact fixture comparison.
- The strongest signal is whether Cargo leaves the lockfile untouched or produces the expected deterministic update during the test run.
