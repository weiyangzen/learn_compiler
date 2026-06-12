# Research: sources/cargo/tests/testsuite/cargo_info/without_requiring_registry_auth/in/Cargo.lock

## Purpose

This lockfile fixture freezes dependency resolution for the scenario at `sources/cargo/tests/testsuite/cargo_info/without_requiring_registry_auth/in/Cargo.lock`.

It pins 2 package entry/entries, allowing the parent test to verify how commands behave when lockfile state already exists.

## Important APIs and Data Structures

- Locked package tuples include `cargo-list-test-fixture 0.0.0`, `my-package 0.1.1+my-package`.
- Lockfile format version is `4`.
- Checksum fields are present, so registry reproducibility is part of the fixture state.

## Control Flow

There is no runtime logic in the file. Cargo reads it during resolution, package selection, or offline/locked/frozen command paths in the enclosing test.

When the parent scenario selects packages inside or outside a workspace, this file constrains which versions Cargo should consider already resolved.

## Dependencies

The fixture depends on Cargo’s lockfile parser and on manifest/package names in sibling files matching the locked entries closely enough for the intended scenario.

Registry or git `source` entries couple the scenario to source-identification rules even when the actual network is mocked or disabled.

## Integration Points

It integrates with nearby `Cargo.toml` and source fixtures under the same `in/` tree; the parent Rust test copies the tree and runs a command that consults this lockfile.

Package names recorded here are the bridge between manifest selection logic and the asserted command output.

## Risks

Lockfiles are brittle fixtures: adding, removing, or reordering dependencies in sibling manifests can invalidate them and produce failures that are about fixture drift rather than command behavior.

Source identifiers make the test sensitive to normalization differences between registry, path, and git resolution code paths.

## Test and Build Signals

Its presence is itself a test/build signal: scenarios named `with_locked`, `with_frozen`, or lockfile-conflict/match variants depend on this file to force specific resolver behavior.

The lockfile contains 2 pinned package entry/entries, which is concrete evidence that deterministic resolution is part of the scenario contract.
