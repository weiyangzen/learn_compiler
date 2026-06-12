# Research: sources/cargo/tests/testsuite/cargo_info/pick_msrv_compatible_package_within_ws_and_use_msrv_from_ws/in/crate2/Cargo.toml

## Purpose

This TOML fixture contributes declarative input for the scenario rooted at `sources/cargo/tests/testsuite/cargo_info/pick_msrv_compatible_package_within_ws_and_use_msrv_from_ws/in/crate2/Cargo.toml`.

It defines package metadata for `crate2`, which is typically consumed by a higher-level Cargo CLI test rather than built in isolation.

## Important APIs and Data Structures

- Named tables: `[package]`.
- Representative keys: `name`, `version`, `rust-version`.

## Control Flow

There is no imperative control flow inside the file; Cargo parses it as manifest/config input during the parent test execution.

Effective behavior comes from how the owning Rust test materializes the fixture tree, runs a command such as `cargo info`, `cargo init`, `cargo new`, or `cargo remove`, and then inspects the resulting diagnostics or rewritten files.

## Dependencies

The file depends on Cargo’s TOML parser and schema rules for whichever manifest role it is playing in the scenario.

## Integration Points

This fixture integrates with a neighboring Rust test module that copies `in/` into a temporary workspace and treats the resulting filesystem as command input.

Package identity fields connect this file to lockfiles, dependency edges, and CLI package-selection arguments that reference `crate2`.

## Risks

Because the file is used as a golden input fixture, even small formatting or key-order changes can alter snapshot expectations in parent tests.

## Test and Build Signals

The strongest signal is indirect: parent tests use this manifest to drive end-to-end Cargo commands and then compare output or rewritten manifests against checked-in expectations.
