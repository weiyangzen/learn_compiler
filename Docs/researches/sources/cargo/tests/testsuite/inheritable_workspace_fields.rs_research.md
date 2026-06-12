# Research: sources/cargo/tests/testsuite/inheritable_workspace_fields.rs

## Purpose
This module is the main conformance suite for `field.workspace = true` inheritance in Cargo manifests. It verifies successful inheritance of package metadata and dependencies from `workspace.package` and `workspace.dependencies`, packaging/publishing normalization, feature/default-feature merge rules, path/git/target-specific dependency inheritance, and a broad set of parse-time errors and warnings.

## Important APIs/data structures
The file is built almost entirely from declarative manifest fixtures created with `project()` and, for some workspace-root cases, `git::repo(...)` rooted at the test checkout. It uses `RegistryBuilder`, `Package`, `Dependency`, and `publish::validate_upload_with_contents` heavily to prove not just local resolution but also normalized package metadata in published crate archives.

Conceptually, the key data structures are Cargo manifest tables: `[workspace.package]`, `[workspace.dependencies]`, member `[package]` entries with `*.workspace = true`, and dependency overrides like `features`, `optional`, and `default-features`. The suite also distinguishes edition-specific behavior, especially the stronger 2024-edition errors around overriding `default-features`.

## Control flow
The file opens with successful metadata and dependency inheritance inside a crate that is itself the workspace root, then expands to published-package validation. It checks that inherited fields like version, authors, include/exclude, readme, license, and dependency versions survive packaging normalization and produce the expected upload metadata.

The middle section covers member-crate inheritance from a separate workspace root. These tests validate package metadata, normal/build/dev dependencies, detailed git dependencies, path dependencies, target-specific dependencies, feature unioning, and optional-override handling. Several tests explicitly read the generated `Cargo.lock` or validate published tarball contents to ensure inheritance affects resolver and packaging output, not just parsing.

The latter section is error and warning focused. It rejects optional workspace dependencies at the root, `workspace = false`, malformed workspace roots, missing workspace roots, attempts to inherit unspecified dependencies or undefined package fields, and use of `workspace = true` inside `[patch]`. It also snapshots transitional warnings for `default-features = false` overrides in pre-2024 editions, the corresponding hard errors in edition 2024, and warnings for unused manifest keys on both workspace and member-side inherited entries.

## Dependencies
The module depends on Cargo's test prelude and a wide slice of `cargo_test_support`: registry builders, published packages with optional features, git repository fixtures, path helpers, package publishing validation, and snapshot helpers. It uses both local path workspaces and synthetic registries, plus git repos for detailed dependency inheritance cases.

## Integration points
This suite sits at the boundary between manifest parsing, resolver input construction, packaging normalization, and publish-time metadata generation. It proves that inherited workspace settings propagate into dependency resolution, `Cargo.lock`, package verification builds, uploaded crate metadata JSON, and normalized `Cargo.toml` files inside packaged archives.

## Risks
The file is large and snapshot-dense, so small wording changes in diagnostics or normalization output can cause many failures. It also codifies edition-specific migration behavior, which means policy changes around `default-features` or inherited metadata can ripple broadly. Because many tests verify exact packaged contents, any change in packaging defaults or normalized manifest formatting is likely to require coordinated updates.

## Test/build signals
Signals include successful `check` and `publish` runs, lockfile content checks, detailed stderr snapshots for warnings/errors, and archive validation through `publish::validate_upload_with_contents`. The publish-oriented cases are especially strong signals because they verify the end-to-end path from inherited manifest fields to normalized crate artifacts and registry upload metadata.
