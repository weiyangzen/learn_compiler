# Research: sources/cargo/tests/testsuite/doc.rs

## Purpose
This file is the comprehensive regression suite for `cargo doc`. It checks target selection, dependency documentation rules, workspace/package scoping, feature-sensitive docs, examples and binaries, output collision detection, message-format contracts, private-items behavior, rustdoc fingerprint invalidation, dep-info-driven rebuilds, and the unstable mergeable-doc-info pipeline.

## Important APIs/Data Structures
- `RustdocFingerprint { rustc_vv: String }`: deserializes Cargo's `.rustdoc_fingerprint.json` marker used to decide whether generated docs should be cleared and rebuilt.
- `project()`, `git`, `Package::new(...)`, `cross_compile`, and `rustc_host()`: build a wide variety of local, workspace, registry, git, and cross-target doc scenarios.
- `p.cargo("doc ...")` with `--workspace`, `--no-deps`, `--examples`, `--message-format`, `--target`, and multiple `-Z` flags: drives the many documentation modes under test.
- `assert_e2e()` and direct HTML/file reads: validate generated outputs, fingerprints, and merged doc-part metadata.
- `masquerade_as_nightly_cargo(...)`: gates unstable features such as `rustdoc-depinfo`, `rustdoc-mergeable-info`, `extern-html-root-url`, and `skip-rustdoc-fingerprint`.
- `BAD_INTRA_LINK_LIB`: shared source used to test rustdoc diagnostics and message formatting.

## Control Flow
The file starts with baseline `cargo doc` behavior: simple docs, no-op reruns, dependencies vs `--no-deps`, only-bin packages, and filename-collision detection across workspace members. It then expands into scope and selection rules for targets, packages, features, examples, private items, workspace-wide docs, and `cargo doc --open`. A large middle section validates message formats and artifact JSON, followed by fingerprint behavior that clears stale doc directories when rustc versioning changes. The final major sections test unstable rebuild tracking via rustdoc dep-info and the newer mergeable-info flow, including per-target fingerprints, re-merge freshness, and workspace aggregation of JSON doc parts.

## Dependencies
- `crate::prelude::*`, `crate::utils::cross_compile::disabled`, and `crate::utils::tools`.
- `cargo_test_support::{project, git, basic_manifest, basic_lib_manifest, cross_compile, rustc_host, symlink_supported, str}`.
- `cargo_test_support::registry::Package` and `cargo_test_support::compare::assert_e2e`.
- `std::fs` and `std::str`, plus `serde` derives on `RustdocFingerprint`.

## Integration Points
This suite spans most of Cargo's documentation subsystem: unit generation, rustdoc command construction, dependency checking versus documentation, target and workspace selection, HTML output layout, JSON message emission, fingerprint-based invalidation, dep-info-driven dirty checking, and postprocessing/merging for split rustdoc parts. It also validates how Cargo mediates rustdoc warnings and failures in verbose and non-verbose modes.

## Risks
`doc.rs` is broad enough that it can fail from changes in rustdoc, Cargo output formatting, workspace semantics, or fingerprint policy. The highest-risk areas are stale-doc invalidation, because incorrect behavior leaves users with misleading HTML, and mergeable-info/dependency tracking, because those features combine unstable rustdoc flags with Cargo-specific freshness logic. Many tests assert exact stderr ordering or filenames, so benign output refactors can still require fixture churn.

## Test/Build Signals
Positive signals include generated `target/doc/.../index.html` files, absence or presence of dependency docs under `--no-deps`, exact JSON `compiler-artifact`/`compiler-message` payloads, preserved or regenerated `.rustdoc_fingerprint.json` files, and `[FRESH]`/`[DIRTY]` transitions for dep-info and merge phases. Negative signals include filename-collision errors, hidden rustdoc command lines on non-verbose failure, stable-channel rejection of unstable `-Z` flags, and doc-directory cleanup when stale fingerprints are intentionally injected.
