# Research: sources/cargo/tests/testsuite/lints/warning/mod.rs

## Purpose
This module is a narrow regression test for a nightly-only manifest warning emitted through Cargo's lint system. It proves that a dummy unstable manifest key (`im-a-teapot`) is surfaced as a warning when the matching `lints.cargo` entry is enabled.

## Important APIs and Data Structures
The test uses `project()` to write a minimal package, `file!["stderr.term.svg"]` to compare terminal-rendered stderr output, and `snapbox::cmd::Command::cargo_ui()` instead of the usual `p.cargo(...)` helper. The manifest tables `cargo-features`, `[lints.cargo]`, and the unstable `im-a-teapot` key are the core data inputs.

## Control Flow
`case()` builds the fixture, launches `cargo check -Zcargo-lints` via the UI harness, masquerades as nightly with both `cargo-lints` and `test-dummy-unstable`, and asserts success with empty stdout plus an SVG-rendered stderr snapshot. The test does not inspect semantic JSON output; it is validating human-facing terminal rendering.

## Dependencies
This file depends on the testsuite prelude, `cargo_test_support::str`, `cargo_test_support::{file, project}`, and the `snapbox` UI command harness. It also depends on the lint name and unstable feature being wired in the underlying Cargo code.

## Integration Points
The module checks the integration between manifest lint generation and the terminal snapshot pipeline used by UI-style tests. It complements `lints_table.rs`, which checks broader parsing and behavior, by pinning a concrete end-user rendering path.

## Risks
Because stderr is stored as a `.term.svg` snapshot, changes in terminal formatting, theming, or diagnostic layout can fail the test even when the lint semantics are unchanged. It is also coupled to the existence of the dummy unstable lint hook.

## Test/Build Signals
Success means the command exits successfully, prints no stdout, and matches the curated SVG stderr artifact. The signal is primarily presentation-level: a warning exists, is emitted under the right flags, and is rendered in the expected UI format.
