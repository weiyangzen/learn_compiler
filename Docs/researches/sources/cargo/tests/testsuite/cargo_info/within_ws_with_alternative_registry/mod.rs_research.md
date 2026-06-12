# Research: sources/cargo/tests/testsuite/cargo_info/within_ws_with_alternative_registry/mod.rs

## Purpose

This Rust file contributes to the Cargo testsuite surface at `sources/cargo/tests/testsuite/cargo_info/within_ws_with_alternative_registry/mod.rs`.

It defines 1 `#[cargo_test]` case(s), so its main purpose is behavioral verification rather than reusable library logic.

## Important APIs and Data Structures

- Local functions: `case`.
- Key helpers/macros: `crate::prelude::*`, `cargo_test_support::registry::Package`, `snapbox::cmd::Command::cargo_ui()`, `assert_ui()`, `Project::from_template`, `file!["stderr.term.svg"]`.
- Imported support surfaces center on `crate::prelude::*`, `cargo_test_support::Project`, `compare::assert_ui`, `registry::RegistryBuilder`, `cargo_test_support::current_dir`, `file`, `super::init_registry_without_token`.

## Control Flow

The file executes 1 test case(s); each case is discovered through the `#[cargo_test]` attribute by the Cargo testsuite harness.

Control flow starts by materializing an input fixture tree with `Project::from_template`, then running a Cargo command in that temporary workspace.

Command execution is modeled through `snapbox::cmd::Command::cargo_ui()`, which builds a process invocation, applies arguments/environment/current directory, and finishes with an assertion chain.

After command execution, filesystem state is validated by comparing the generated workspace against an expected `out` directory subset.

## Dependencies

Primary dependencies are the imported test-support crates and local helpers rather than production Cargo modules directly.

Registry-backed scenarios depend on the synthetic registry machinery in `cargo_test_support::registry` to publish packages and resolve metadata deterministically.

CLI assertion behavior depends on Snapbox UI helpers, including golden-file comparisons through `file![..]` fixtures when present.

`crate::prelude::*` supplies the test harness conventions, especially the `#[cargo_test]` macro environment and common assertion extensions.

## Integration Points

Golden-output fixtures under the same directory are part of the contract: the test compares actual stdout/stderr against checked-in snapshot files.

Fixture directories such as `in/` and `out/` are external integration points; the code assumes their structure and validates command side effects against them.

The module integrates with the parent `cargo_info` support layer through `init_registry_without_token`, which shapes registry authentication behavior for these tests.

## Risks

Snapshot-style assertions are sensitive to user-facing wording, formatting, and platform normalization, so legitimate CLI changes can require coordinated fixture updates.

Template-based scenarios can become stale if the expected workspace layout changes but fixture `out/` trees are not updated in lockstep.

Registry scenarios encode assumptions about index state and package metadata; subtle resolver or authentication changes can break them in ways that look unrelated to the local test body.

## Test and Build Signals

The presence of 1 `#[cargo_test]` attribute(s) is the strongest build signal: the file is expected to compile into the testsuite and run automatically.

Filesystem verification via `assert_ui().subset_matches` shows the test cares about generated project contents, not only process output.

The module is anchored to the `cargo_ui` runner, indicating it validates end-to-end CLI behavior rather than internal unit-level APIs.
