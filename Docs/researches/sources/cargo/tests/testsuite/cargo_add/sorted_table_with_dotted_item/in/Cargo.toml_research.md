# Research: sources/cargo/tests/testsuite/cargo_add/sorted_table_with_dotted_item/in/Cargo.toml

## Purpose

This manifest is a Cargo test fixture for the `cargo_add/sorted_table_with_dotted_item` scenario in the Cargo testsuite. It defines package metadata for `cargo-list-test-fixture` on edition `2015`.

## Important APIs/Data Structures

- `[package]` table with keys `edition, name, version`
- `[workspace]` table present but empty
- `[dependencies]` table with keys `my-build-package1, toml, versioned-package`
- `package.name` = `cargo-list-test-fixture`
- `package.version` = `0.0.0`
- `package.edition` = `2015`

## Control Flow

- Cargo reads this file first to decide whether the fixture is a package, a workspace member, or an intentionally invalid input.
- Dependency and feature tables then drive the behavior under test, usually a `cargo add` rewrite, inheritance detection, or lockfile update path.
- Named dependencies exposed here include `my-build-package1`, `toml`, `versioned-package`.

## Dependencies

- Cargo's manifest parser and dependency resolver are the primary consumers.
- This fixture is paired with `sources/cargo/tests/testsuite/cargo_add/sorted_table_with_dotted_item/in/src/lib.rs`, `sources/cargo/tests/testsuite/cargo_add/sorted_table_with_dotted_item/mod.rs` in the same scenario template.
- The file also depends on the `cargo add` command preserving or rewriting TOML shape exactly as the harness expects.

## Integration Points

- Integration is through the `cargo_add/sorted_table_with_dotted_item` test case, which copies this fixture into a temporary project and executes Cargo commands against it.

## Risks

- Small formatting changes can invalidate snapshot-based tests even when Cargo behavior is otherwise correct.
- If this file is intentionally invalid, normalizing it accidentally would erase the negative test coverage.

## Test/Build Signals

- The file is small (15 lines), which is typical of a fixture that is consumed through a sibling Rust test harness rather than directly executed.
- Primary success signals are whether Cargo parses or rejects the manifest as intended, and whether the harness observes the expected rewritten manifest or diagnostics.
