# Research: sources/cargo/tests/testsuite/lints/non_kebab_case_bins.rs

## Purpose
This file tests the `cargo::non_kebab_case_bins` lint, which encourages kebab-case binary names regardless of whether the binary name comes from explicit manifest metadata, the package name, filesystem conventions, or script mode.

## Important APIs/Data Structures
- `project()` constructs package and script fixtures.
- Manifest patterns under test: explicit `[[bin]] name`, implicit binary name derived from `package.name`, implicit name derived from `src/bin/<stem>.rs`, and script-mode file stem.
- `masquerade_as_nightly_cargo(&["cargo-lints"])` or `&["cargo-lints", "script"]` enables the relevant unstable paths.

## Control Flow
- `bin_name_explicit` checks the direct `[[bin]].name` case and expects a fix-it that rewrites `foo_bar` to `foo-bar`.
- `bin_name_from_package` covers implicit bin naming from `package.name` and verifies Cargo suggests either renaming the package or adding an explicit `[[bin]]`.
- `bin_name_from_path` covers the file-stem case under `src/bin`.
- `bin_name_from_script_name` covers `-Zscript` mode, where both edition-defaulting and non-kebab binary naming can appear in one run.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates manifest parsing, target discovery, script-mode manifest synthesis, and lint suggestion generation.
- Shows that bin-name lints can point to generated executable paths as evidence while still suggesting edits in the manifest or filesystem source.

## Risks
- The file spans multiple sources of truth for the binary name. Refactoring target inference can accidentally fix one path while regressing another.
- Script mode is unstable and has extra warning noise about default editions, so output ordering can be fragile.

## Test/Build Signals
- All cases use warning-level behavior and continue through fetch/check flows.
- The core signal is exact stderr content, especially the help text that identifies the right origin of the offending binary name.
