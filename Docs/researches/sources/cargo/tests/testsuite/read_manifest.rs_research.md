# Research: sources/cargo/tests/testsuite/read_manifest.rs

## Purpose
This file is a focused regression suite for the `cargo read-manifest` command. It verifies that Cargo can locate a manifest from the current directory or an explicit `--manifest-path`, rejects directory paths with actionable help, and reports the resolved `readme` field correctly in the emitted JSON when the manifest specifies it directly, suppresses it, or relies on default README discovery.

## Important APIs/Data Structures
- `basic_bin_manifest_with_readme(name, readme_filename) -> String`: Local helper that builds a compact binary-package manifest with a configurable `readme` field.
- `basic_bin_manifest("foo")`: Imported manifest helper for the common package shape without custom readme behavior.
- `main_file(...)`: Generates a minimal source file for the test package's binary target.
- `project()`: Creates a temporary package layout used as the input for `cargo read-manifest`.
- `p.cargo(...)`: Spawns Cargo with optional `.cwd(...)`, `.arg(...)`, `.with_stdout_data(...)`, `.with_stderr_data(...)`, and `.with_status(...)` assertions.
- `str![[...]].is_json()`: Matches the command output as JSON while only pinning relevant fields such as `"readme"`.

## Control Flow
- The file first covers manifest-path resolution:
  - relative path to `Cargo.toml`,
  - absolute path to `Cargo.toml`,
  - relative path to a directory containing `Cargo.toml` (expected error),
  - absolute directory path (expected error),
  - implicit current-directory discovery.
- The second half focuses on readme resolution in the JSON output:
  - explicit `readme = "SomeReadme.txt"` should be preserved,
  - default discovery should pick `README.md`, `README.txt`, or `README` when present,
  - `readme = false` should suppress autodetection and produce `null`,
  - `readme = true` should trigger autodetection and return `README.md` when available.
- `cargo_read_manifest_default_readme` uses a small closure to run the same assertion pattern against multiple README filename variants without duplicating the full project setup.
- Every test executes the command and asserts directly against stdout or stderr; there are no side effects beyond the temporary test package.

## Dependencies
- `crate::prelude::*` supplies the Cargo integration-test harness and assertion methods.
- `cargo_test_support` provides:
  - manifest helpers (`basic_bin_manifest`),
  - source file generation (`main_file`),
  - temporary project construction (`project`),
  - output fixture matching (`str!`).
- The file has no direct standard library dependencies, reflecting its narrow focus on CLI behavior.

## Integration Points
- The file integrates with Cargo's manifest-path resolution logic, ensuring CLI argument handling distinguishes files from directories and surfaces a useful help hint when `Cargo.toml` exists below the provided directory.
- It also integrates with manifest normalization/serialization, specifically the logic that resolves the `readme` field before emitting JSON.
- Default README detection ties this suite to filesystem probing rules. If Cargo changes precedence or supported README filenames, this file should catch it.
- Because assertions use JSON matching rather than internal APIs, the tests guard the external contract of `cargo read-manifest` as consumed by tooling.

## Risks
- The suite is intentionally narrow and only asserts the `readme` field plus generic JSON shape. Broader manifest serialization regressions could slip through if they do not affect these specific fixtures.
- Output matching depends on the error/help wording for directory paths. UX copy changes will cause failures even if path validation remains correct.
- README autodetection coverage is limited to a few canonical names and one `readme = true` case, so platform- or case-sensitivity edge cases are not represented here.

## Test/Build Signals
- Successful cases emit JSON on stdout and are checked with `.is_json()`, making these tests useful signals for both command success and output-shape validity.
- Error cases require status `101` and explicit `[ERROR]` plus `[HELP]` diagnostics, so they guard user-facing CLI guidance.
- The repeated `readme` assertions provide direct regression coverage for normalization rules that are easy to break when refactoring manifest parsing.
