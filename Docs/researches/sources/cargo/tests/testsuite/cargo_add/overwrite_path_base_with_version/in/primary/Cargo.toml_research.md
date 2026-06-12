# Research: sources/cargo/tests/testsuite/cargo_add/overwrite_path_base_with_version/in/primary/Cargo.toml

## Purpose

This manifest is a Cargo test fixture for the `cargo_add/overwrite_path_base_with_version` scenario in the Cargo testsuite. It defines package metadata for `cargo-list-test-fixture` on edition `2015`.

## Important APIs/Data Structures

- `[package]` table with keys `edition, name, version`
- `[workspace]` table present but empty
- `[dependencies]` table with keys `cargo-list-test-fixture-dependency`
- `package.name` = `cargo-list-test-fixture`
- `package.version` = `0.0.0`
- `package.edition` = `2015`

## Control Flow

- Cargo reads this file first to decide whether the fixture is a package, a workspace member, or an intentionally invalid input.
- Dependency and feature tables then drive the behavior under test, usually a `cargo add` rewrite, inheritance detection, or lockfile update path.
- Named dependencies exposed here include `cargo-list-test-fixture-dependency`.

## Dependencies

- Cargo's manifest parser and dependency resolver are the primary consumers.
- This fixture is paired with `sources/cargo/tests/testsuite/cargo_add/overwrite_path_base_with_version/in/primary/src/lib.rs` in the same scenario template.
- The file also depends on the `cargo add` command preserving or rewriting TOML shape exactly as the harness expects.

## Integration Points

- Integration is through the `cargo_add/overwrite_path_base_with_version` test case, which copies this fixture into a temporary project and executes Cargo commands against it.
- Relative path dependencies in this file integrate with adjacent fixture directories rather than the external registry.

## Risks

- Small formatting changes can invalidate snapshot-based tests even when Cargo behavior is otherwise correct.
- If this file is intentionally invalid, normalizing it accidentally would erase the negative test coverage.
- Source-selection fields are mutually exclusive in Cargo; conflicting combinations are usually the exact condition the scenario is probing.

## Test/Build Signals

- The file is small (11 lines), which is typical of a fixture that is consumed through a sibling Rust test harness rather than directly executed.
- Primary success signals are whether Cargo parses or rejects the manifest as intended, and whether the harness observes the expected rewritten manifest or diagnostics.
