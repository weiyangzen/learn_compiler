# Research: sources/cargo/tests/testsuite/profile_custom.rs

## Purpose
This file tests Cargo's named custom profiles. It verifies manifest syntax rules, inheritance requirements, reserved names, interaction with existing CLI flags, clean/build directory behavior, and how custom profiles inherit and override per-package settings from built-in profiles.

## Important APIs/Data Structures
- Custom profiles are declared as `[profile.<name>]` sections with a required `inherits` field unless the profile is `dev` or `release`.
- `basic_lib_manifest` and `project()` generate small dependency graphs for override precedence checks.
- Command-line usage under test includes `build --profile=...`, `clean --profile=...`, and legacy commands like `rustc`, `fix`, and `check`.
- Snapshot assertions verify both parse diagnostics and the selected profile name in finished build output.

## Control Flow
The opening tests validate syntax and policy: root profiles may not specify `inherits`, non-root profiles must specify it, profile names must use a constrained character set, and `dir-name` is currently disabled even though some internal machinery still exists. The next block verifies inheritance errors, including nonexistent parents, self-inheritance, and multi-profile loops. `overrides_with_custom` is the behavioral core of the file: it shows that package-specific overrides from `dev` are inherited into a custom profile, but the custom profile can also add or replace its own overrides. The remaining tests cover CLI conflicts (`--profile` vs `--release`/`--debug`), cleaning outputs for release vs custom target directories, rejection of unknown or reserved profile names, and support for legacy commands that had `--profile` before generalized custom profile support existed.

## Dependencies
- `crate::prelude::*` for the harness.
- `cargo_test_support::{basic_lib_manifest, project, str}` for synthetic crates and snapshot assertions.
- No registry interaction is needed; the scenarios are local and manifest-focused.

## Integration Points
- Manifest parser and semantic validation for custom profile declarations.
- Profile inheritance engine and override propagation.
- CLI argument parsing for commands supporting `--profile`.
- Target directory naming and `cargo clean` behavior for built-in vs custom profiles.

## Risks
- Reserved-name validation is partly UX policy and partly safety; regressions can allow ambiguous or misleading profile names.
- `clean` behavior depends on target directory conventions, so changes there can accidentally wipe or preserve the wrong outputs.
- Inherited package overrides are easy to misapply when custom profile resolution is refactored.
- Legacy command support (`cargo rustc`, `cargo fix`, `cargo check`) has separate code paths that may drift from `cargo build`.

## Test/Build Signals
- Most validation tests expect immediate status-101 failures with targeted error messages.
- Behavioral tests assert verbose rustc flags, especially `codegen-units`, to prove the selected profile actually took effect.
- `clean_custom_dirname` checks on-disk directories directly after different clean commands, giving filesystem-level confirmation of profile-specific cleanup.
