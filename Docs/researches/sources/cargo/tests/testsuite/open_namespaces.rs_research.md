# Research: sources/cargo/tests/testsuite/open_namespaces.rs

## Purpose
This file tests Cargo's unstable `open-namespaces` feature, covering manifest parsing, implicit and explicit target naming, script manifests, package IDs, update specs, and publish rejection.

## Important APIs/Data Structures
- `project()` and `cargo_test_support::project()` for normal and script-style fixtures.
- `.masquerade_as_nightly_cargo(&["open-namespaces"])` and `&["script", "open-namespaces"]` for unstable feature gating.
- `read-manifest`, `pkgid`, `update`, and `publish` commands under namespaced package names like `foo::bar`.
- JSON manifest snapshots showing namespaced `name` and `id` values.

## Control Flow
The first test verifies that a namespaced package fails without opting into `cargo-features = ["open-namespaces"]`. Subsequent tests validate successful manifest parsing for implicit lib and bin targets, explicit bin naming, and a script manifest whose filename contains a namespace separator. The later tests verify that generated package IDs and update specs accept namespaced names/pkgids, and that publishing such a package is rejected with a clear unstable-feature-specific error.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::{project, str}`
- `RegistryBuilder` inside the publish test

## Integration Points
This file exercises unstable manifest parsing, target inference, package ID generation, update-spec parsing, `-Zscript` interaction, and packaging/publish validation for namespaced crate identities.

## Risks
Because the feature is unstable, all behavior here is subject to redesign. The tests are tightly coupled to current diagnostics and JSON IDs, so any change to namespace syntax or stabilization path will require synchronized updates.

## Test/Build Signals
Signals include exact error text for missing feature opt-in, JSON snapshots with namespaced names and IDs, successful `pkgid`/`update` handling, and a publish failure that explicitly cites `open-namespaces` as unsupported for uploads.
