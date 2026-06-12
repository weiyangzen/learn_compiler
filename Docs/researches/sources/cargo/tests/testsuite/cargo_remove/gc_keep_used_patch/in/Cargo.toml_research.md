# Research: sources/cargo/tests/testsuite/cargo_remove/gc_keep_used_patch/in/Cargo.toml

## Purpose

This TOML fixture contributes declarative input for the scenario rooted at `sources/cargo/tests/testsuite/cargo_remove/gc_keep_used_patch/in/Cargo.toml`.

Workspace configuration is part of the point of the fixture, so member discovery/inheritance behavior is likely what the parent test is exercising.

## Important APIs and Data Structures

- Named tables: `[workspace]`, `[patch.crates-io]`.
- Representative keys: `members`, `serde`.

## Control Flow

There is no imperative control flow inside the file; Cargo parses it as manifest/config input during the parent test execution.

Effective behavior comes from how the owning Rust test materializes the fixture tree, runs a command such as `cargo info`, `cargo init`, `cargo new`, or `cargo remove`, and then inspects the resulting diagnostics or rewritten files.

Workspace inheritance and package selection semantics are therefore driven by table layout and path placement rather than runtime code in this file.

## Dependencies

The file depends on Cargo’s TOML parser and schema rules for whichever manifest role it is playing in the scenario.

Workspace-aware tests also depend on parent/child directory placement, because relative location determines membership and inheritance.

Path dependencies introduce filesystem coupling: sibling crates referenced here must exist in the expected locations for the scenario to resolve.

## Integration Points

This fixture integrates with a neighboring Rust test module that copies `in/` into a temporary workspace and treats the resulting filesystem as command input.

Non-package tables such as patch/replace/profile entries act as integration hooks for manifest-editing commands, especially the `cargo remove` GC scenarios.

## Risks

Because the file is used as a golden input fixture, even small formatting or key-order changes can alter snapshot expectations in parent tests.

Relative path references can break if the fixture directory is moved or copied incorrectly, making failures look like resolver regressions.

## Test and Build Signals

The strongest signal is indirect: parent tests use this manifest to drive end-to-end Cargo commands and then compare output or rewritten manifests against checked-in expectations.

Presence of workspace tables indicates the scenario is buildable only in the context of a directory tree, not as a standalone single-manifest sample.
