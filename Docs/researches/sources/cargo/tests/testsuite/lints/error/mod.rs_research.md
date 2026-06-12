# Research: sources/cargo/tests/testsuite/lints/error/mod.rs

## Purpose
This file is a UI-style regression for error rendering of cargo lints. It focuses on one denied manifest lint and snapshots the terminal-formatted diagnostic output, including styling and layout, not just text content.

## Important APIs/Data Structures
- `project()` constructs a manifest that triggers the dummy `im_a_teapot` lint.
- `snapbox::cmd::Command::cargo_ui()` runs Cargo in UI-test mode.
- `file!["stderr.term.svg"]` is the golden artifact containing the expected rendered stderr output.
- `masquerade_as_nightly_cargo(&["cargo-lints", "test-dummy-unstable"])` enables the unstable lint machinery and the dummy lint itself.

## Control Flow
- The single `case` test builds a project, runs `cargo check -Zcargo-lints`, asserts exit code `101`, requires empty stdout, and compares stderr against the SVG snapshot.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::{file, project, str}`.
- `snapbox` UI assertion support.

## Integration Points
- Integrates Cargo's lint diagnostics with the UI-testing layer used for rich terminal output snapshots.
- Depends on the dummy unstable lint feature path already used elsewhere in the lints suite.

## Risks
- This test is intentionally brittle with respect to formatting changes. Even harmless diagnostic layout adjustments can require snapshot updates.
- Because it snapshots a rendered terminal artifact, changes in the UI harness or rendering backend may surface here before they appear in plain-text tests.

## Test/Build Signals
- Status `101`, empty stdout, and exact `stderr.term.svg` equality are the core signals.
- The file does not validate build behavior; it validates diagnostic presentation fidelity.
