# Research: sources/cargo/tests/testsuite/bad_manifest_path.rs

## Purpose

This file verifies Cargo's behavior when `--manifest-path` points to something invalid. Its main concern is consistent diagnostics when callers pass a directory instead of a manifest file, or pass nested paths that do not exist, across a wide range of Cargo subcommands.

## Important APIs and Data Structures

- `assert_bad_manifest_path(...)` is the core helper. It builds a minimal binary package, invokes a chosen Cargo command with `--manifest-path`, forces the current working directory to the parent of the package root, and asserts the expected failure output.
- `project()` creates the fixture package, using `basic_bin_manifest("foo")` plus `main_file(...)` to supply a valid baseline manifest and source file.
- The command harness uses `.with_status(101)` and `.with_stderr_data(...)` for most commands.
- `verify-project` is the exception. Those tests assert `.with_status(1)` and JSON output on stdout using `str!(...).is_json().against_jsonlines()`, reflecting the different contract of that subcommand.
- `IntoData` in the helper signature lets each test pass either plain stderr text or structured matcher data without duplicating harness code.

## Control Flow

1. `assert_bad_manifest_path(...)` builds a single standard project fixture and centralizes the common failure invocation logic.
2. Most tests call that helper with one of two bad path patterns:
   - `foo`, which is a directory containing `Cargo.toml` and should trigger a "directory but expected a file" error plus a help hint.
   - deeper paths like `foo/bar`, `foo/bar/baz`, or `foo/bar/baz/Cargo.toml`, which should trigger "does not exist".
3. The same invalid-path matrix is replayed across many commands: `bench`, `check`, `clean`, `doc`, `fetch`, `generate-lockfile`, `package`, `pkgid`, `publish`, `read-manifest`, `run`, `rustc`, `test`, and `update`.
4. The last four tests switch to `verify-project`, which exposes the same validation failures as structured JSON rather than stderr text, so they bypass the helper and assert the exact JSON payload shape.

## Dependencies

- `crate::prelude::*` for the Cargo test framework.
- `cargo_test_support::{basic_bin_manifest, main_file, project, str}` for fixture creation and golden-output matchers.
- Cargo commands under test, especially the shared `--manifest-path` argument handling and the specialized `verify-project` output path.

## Integration Points

- CLI argument validation: this file ensures multiple Cargo subcommands share the same manifest-path interpretation rules.
- Filesystem probing: Cargo must distinguish a directory containing a manifest from a missing path and emit the right hint.
- Human-facing diagnostics: most commands expose these failures on stderr with the standard Cargo exit code.
- Machine-facing diagnostics: `verify-project` must surface the same invalidity through JSON output, so tooling built on Cargo can consume the error deterministically.

## Risks

- The file duplicates the same path-validation matrix across many subcommands, so broad CLI wording changes will cause many synchronized test failures.
- Because the tests intentionally run from the parent directory, regressions in path normalization or cwd handling can break many commands at once.
- `verify-project` has a different exit-code and output contract from the rest; changes to its JSON schema would require special handling rather than simple shared updates.
- Coverage is narrow by design: it validates bad paths, not successful edge cases such as symlinks, alternate relative prefixes, or platform-specific path semantics.

## Test/Build Signals

- Standard Cargo commands are expected to fail with exit status `101` and stderr diagnostics.
- `verify-project` is expected to fail with exit status `1` and emit a JSON array containing an `invalid` message.
- The presence of `[HELP] [ROOT]/foo/Cargo.toml exists` is an important signal that Cargo detected a directory containing a manifest rather than a generic missing path.
- The repeated reuse across commands is itself a signal: manifest-path validation should happen early and consistently before each command's main execution path.
