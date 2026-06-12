# Research: sources/cargo/tests/testsuite/verify_project.rs

## Purpose
This file verifies the `cargo verify-project` command's narrow contract: given a manifest path or current directory, Cargo should emit machine-readable JSON indicating manifest validity instead of building the project.

## Important APIs/Data Structures
- `project()` builds minimal throwaway packages for the harness.
- `basic_bin_manifest` and `main_file` generate standard manifest and source fixtures.
- `p.cargo(...)` drives command execution with `cwd`, `arg`, `with_stdout_data`, and `with_status`.
- Output payloads are small JSON objects such as `{"success":"true"}` and `{"invalid":"..."}` that represent the external interface under test.

## Control Flow
- The first two tests validate manifest-path resolution for relative and absolute `Cargo.toml` arguments from a parent working directory.
- A third test checks the default current-directory resolution path.
- `cargo_verify_project_honours_unstable_features` runs the same manifest twice: once with nightly masquerading to accept an unstable feature, then again on stable to ensure the failure is surfaced as JSON invalid output.
- `verify_project_invalid_toml_syntax` feeds malformed TOML and checks that parse diagnostics are serialized into the invalid result.

## Dependencies
- Depends on `crate::prelude::*` and `cargo_test_support::{project, basic_bin_manifest, main_file, str}`.
- Integrates with the `verify-project` command implementation rather than compilation, resolver, or build graph code.

## Integration Points
- Guards the JSON interface consumed by scripts and tools that want a manifest validity probe without full metadata generation.
- Couples to manifest parsing, unstable feature gating, and manifest-path resolution logic in Cargo CLI command handling.

## Risks
- The command's JSON shape is intentionally tiny; changing key names or wording would break external automation and these tests.
- Error-message assertions embed parser text, so TOML parser upgrades can require coordinated fixture updates.
- Coverage is intentionally focused; it does not validate richer manifest semantic errors beyond unstable features and syntax failures.

## Test/Build Signals
- All assertions are on stdout JSON, not stderr, reflecting that this command is meant to be machine-consumable.
- Stable versus nightly behavior is explicitly distinguished through `masquerade_as_nightly_cargo`.
- No build artifacts are produced; success is entirely command-exit and JSON-output based.
