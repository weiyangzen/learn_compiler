# Research: sources/cargo/tests/testsuite/cargo_remove/remove-target.in/Cargo.toml

## Purpose

This TOML fixture contributes declarative input for the scenario rooted at `sources/cargo/tests/testsuite/cargo_remove/remove-target.in/Cargo.toml`.

It defines package metadata for `cargo-remove-target-test-fixture`, which is typically consumed by a higher-level Cargo CLI test rather than built in isolation.

Dependency tables are present, so the fixture also encodes resolver and manifest-editing expectations.

## Important APIs and Data Structures

- Named tables: `[package]`, `[target.x86_64-unknown-freebsd.build-dependencies]`, `[target.wasm32-unknown-unknown.build-dependencies]`, `[dependencies]`, `[target.wasm32-unknown-unknown.dependencies]`, `[dev-dependencies]`, `[target.wasm32-unknown-unknown.dev-dependencies]`, `[features]`.
- Array-of-table sections: `[[bin]]`.
- Representative keys: `name`, `version`, `edition`, `path`, `semver`, `docopt`, `rustc-serialize`, `toml`, `clippy`, `dbus`, `regex`, `serde`, ...

## Control Flow

There is no imperative control flow inside the file; Cargo parses it as manifest/config input during the parent test execution.

Effective behavior comes from how the owning Rust test materializes the fixture tree, runs a command such as `cargo info`, `cargo init`, `cargo new`, or `cargo remove`, and then inspects the resulting diagnostics or rewritten files.

## Dependencies

The file depends on Cargo’s TOML parser and schema rules for whichever manifest role it is playing in the scenario.

Path dependencies introduce filesystem coupling: sibling crates referenced here must exist in the expected locations for the scenario to resolve.

## Integration Points

This fixture integrates with a neighboring Rust test module that copies `in/` into a temporary workspace and treats the resulting filesystem as command input.

Package identity fields connect this file to lockfiles, dependency edges, and CLI package-selection arguments that reference `cargo-remove-target-test-fixture`.

## Risks

Because the file is used as a golden input fixture, even small formatting or key-order changes can alter snapshot expectations in parent tests.

Relative path references can break if the fixture directory is moved or copied incorrectly, making failures look like resolver regressions.

## Test and Build Signals

The strongest signal is indirect: parent tests use this manifest to drive end-to-end Cargo commands and then compare output or rewritten manifests against checked-in expectations.

Dependency declarations indicate resolver or manifest-editing behavior is part of the expected test surface.
