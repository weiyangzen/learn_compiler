# Research: sources/cargo/tests/testsuite/lints/inherited/mod.rs

## Purpose
This file is a UI-style regression test for workspace lint inheritance. It validates how Cargo reports an inherited workspace lint configuration when a member opts into `[lints] workspace = true`.

## Important APIs/Data Structures
- `project()` creates a workspace root with `[workspace.lints.cargo]` and a member manifest with `[lints] workspace = true`.
- `snapbox::cmd::Command::cargo_ui()` drives the command in snapshot mode.
- `file!["stderr.term.svg"]` stores the expected terminal-rendered diagnostic.

## Control Flow
- The single `case` test builds the workspace, runs `cargo check -Zcargo-lints`, expects exit code `101`, requires empty stdout, and snapshots stderr against the SVG fixture.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::{file, project, str}`.
- `snapbox` UI snapshot support.

## Integration Points
- Connects workspace-level lint configuration, package opt-in via `[lints] workspace = true`, and Cargo's rich diagnostic rendering path.
- Works as a narrow integration test for the same inheritance model that broader textual tests in `lints/mod.rs` exercise.

## Risks
- Like other UI snapshot tests, it is sensitive to diagnostic formatting changes even if semantic behavior stays correct.
- The file only covers the inherited case; regressions in the non-inherited warning path must be caught elsewhere.

## Test/Build Signals
- Exact rendered stderr snapshot and status `101` are the authoritative signals.
- The empty-stdout assertion ensures diagnostics stay on stderr in UI mode.
