# Research: sources/cargo/tests/testsuite/cargo_add/detect_workspace_inherit_path_base/in/deps/dependency/Cargo.toml

## Purpose

This manifest is a Cargo test fixture for the `cargo_add/detect_workspace_inherit_path_base` scenario in the Cargo testsuite. It defines package metadata for `foo` on edition `2015`.

## Important APIs/Data Structures

- `[package]` table with keys `edition, name, version`
- `package.name` = `foo`
- `package.version` = `0.0.0`
- `package.edition` = `2015`

## Control Flow

- Cargo reads this file first to decide whether the fixture is a package, a workspace member, or an intentionally invalid input.
- Dependency and feature tables then drive the behavior under test, usually a `cargo add` rewrite, inheritance detection, or lockfile update path.

## Dependencies

- Cargo's manifest parser and dependency resolver are the primary consumers.
- This fixture is paired with `sources/cargo/tests/testsuite/cargo_add/detect_workspace_inherit_path_base/in/deps/dependency/src/lib.rs` in the same scenario template.
- The file also depends on the `cargo add` command preserving or rewriting TOML shape exactly as the harness expects.

## Integration Points

- Integration is through the `cargo_add/detect_workspace_inherit_path_base` test case, which copies this fixture into a temporary project and executes Cargo commands against it.
- Because the path sits in a workspace-oriented scenario, sibling manifests provide inherited dependency or membership context.
- Relative path dependencies in this file integrate with adjacent fixture directories rather than the external registry.

## Risks

- Small formatting changes can invalidate snapshot-based tests even when Cargo behavior is otherwise correct.
- If this file is intentionally invalid, normalizing it accidentally would erase the negative test coverage.
- Workspace inheritance cases are sensitive to subtle key placement such as `workspace = true`, optional flags, and feature merging.
- Source-selection fields are mutually exclusive in Cargo; conflicting combinations are usually the exact condition the scenario is probing.

## Test/Build Signals

- The file is small (4 lines), which is typical of a fixture that is consumed through a sibling Rust test harness rather than directly executed.
- Primary success signals are whether Cargo parses or rejects the manifest as intended, and whether the harness observes the expected rewritten manifest or diagnostics.
