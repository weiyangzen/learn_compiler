# Research: sources/cargo/tests/testsuite/utils/ext.rs

## Purpose
This file adds small extension traits used throughout the testsuite to standardize how Cargo commands are spawned. It reduces repeated boilerplate around locating the cargo binary, setting the `CARGO` environment variable, and applying UI-style test defaults.

## Important APIs/Data Structures
- `CargoProjectExt` trait:
  - `fn cargo(&self, cmd: &str) -> Execs`
  - implemented for `cargo_test_support::Project`
- `cargo_exe() -> PathBuf`:
  - resolves the Cargo binary via `snapbox::cmd::cargo_bin!("cargo")`
- `CargoCommandExt` trait:
  - `fn cargo_ui() -> Self`
  - implemented for `snapbox::cmd::Command`
- `Execs`, `Project`, `ArgLineCommandExt`, `TestEnvCommandExt`, and `compare::assert_ui()` are the main imported support types.

## Control Flow
`Project::cargo(...)` extension flow:
1. Resolve the cargo executable path.
2. Build a process from the test project.
3. Set `CARGO=<path>` in the child environment.
4. Parse the user-supplied argument string with `.arg_line(cmd)`.
5. Return the configured `Execs` builder for further assertions.

`Command::cargo_ui()` flow:
1. Construct a `snapbox` command pointing at Cargo.
2. Attach UI assertion normalization via `compare::assert_ui()`.
3. Force terminal color and hyperlink env vars on.
4. Apply standard test environment setup with `.test_env()`.

## Dependencies
- `std::path::PathBuf`
- `cargo_test_support::{ArgLineCommandExt, Execs, Project, TestEnvCommandExt, compare}`
- `snapbox::cmd`

## Integration Points
- Used pervasively across testsuite files so fixture projects can call `p.cargo("build")` directly.
- Couples `cargo_test_support` projects with `snapbox` command resolution and UI normalization.
- Ensures Cargo child processes see the exact binary path under test through the `CARGO` environment variable.

## Risks
- This file is tiny but foundational; any change to command construction semantics affects nearly every testsuite file.
- String-based `.arg_line(cmd)` is convenient but means callers rely on shell-like splitting behavior encoded in `ArgLineCommandExt`.
- `cargo_ui()` bakes in environment defaults such as color and hyperlinks, which can hide bugs that only appear under different terminal settings.

## Test/Build Signals
- There are no direct tests here, but successful execution across the broader testsuite is an indirect signal that:
  - Cargo binary resolution works,
  - test environments are consistent,
  - project-scoped process creation is wired correctly.
- If this file regresses, failures would appear widely and early across unrelated test modules.
