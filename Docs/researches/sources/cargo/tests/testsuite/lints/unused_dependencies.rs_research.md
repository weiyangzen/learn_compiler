# Research: sources/cargo/tests/testsuite/lints/unused_dependencies.rs

## Purpose
This file exercises Cargo's `cargo::unused_dependencies` lint across normal, build, dev, target-specific, optional, renamed, transitive, and workspace-selection scenarios. Its job is to prove that Cargo reports unused manifest entries from the manifest layer, not just rustc's `unused_crate_dependencies`, and that the warning remains stable across fresh and replayed builds.

## Important APIs and Data Structures
The tests are built with `cargo_test_support::project` and published registry fixtures created with `cargo_test_support::registry::Package`. Assertions rely on the `cargo_test_support::str!` snapshot helper and `CargoCommandExt` methods such as `masquerade_as_nightly_cargo`, `with_stderr_data`, `with_status`, `env`, and target/package selectors. The file also uses `rustc_host()` to build host-target-specific dependency tables.

## Control Flow
Each test publishes a small dependency graph, writes a synthetic project, runs `cargo check` or `cargo test` with `-Zcargo-lints`, and matches stderr against an expected warning or non-warning path. Coverage moves from simple one-dependency cases into harder distinctions: build-deps versus runtime deps, dev usage only under `--all-targets`, optional features, renamed packages, path dependencies inside workspaces, pinned transitive dependencies, feature-activating transitive dependencies, and warning replay on a second run. The closing tests show that manifest lint output is intentionally unaffected by crate-level attributes or `RUSTFLAGS` that would change rustc's own `unused_crate_dependencies` behavior.

## Dependencies
This file depends on the testsuite prelude, the Cargo test support registry/project builders, and nightly-only `cargo-lints` behavior. It does not define helper functions; instead it composes many small self-contained fixtures around the standard harness APIs.

## Integration Points
The tests sit at the seam between manifest parsing, package/target selection, dependency graph activation, and Cargo's warning emission pipeline. They also validate interactions with workspace membership, excluded path dependencies, feature activation, and the caching/replay path that prints warnings without recompiling.

## Risks
This suite is snapshot-heavy and sensitive to wording, warning ordering, and target-selection semantics. Because many cases encode current limitations, especially indistinguishable normal/dev dependency usage and transitive activation behavior, a refactor in dependency usage tracking could require broad snapshot updates or reveal latent policy mismatches between Cargo linting and rustc linting.

## Test/Build Signals
The dominant success signal is exact stderr text containing `unused dependency` warnings with removal help. Negative cases prove absence of warnings by expecting clean `FINISHED` output, and replay cases verify that warnings still appear when the second run is fresh. Package-selection tests additionally confirm that `-p`, workspace default selection, and target flags scope the lint to the intended manifests.
