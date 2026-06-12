# Research: sources/cargo/tests/testsuite/package_message_format.rs

## Purpose
This file tests the unstable `cargo package --list --message-format ...` interface. Its scope is narrow: gating the flag behind nightly plus `-Z unstable-options`, requiring `--list`, and validating both human-readable and JSON outputs for single-package and workspace package listing.

## Important APIs/data structures
- `project()` from `cargo_test_support` builds minimal package and workspace fixtures.
- `p.cargo(...)` drives the command under test and is combined with `.with_status(...)`, `.with_stderr_data(...)`, `.with_stdout_data(...)`, and `.run()`.
- `.masquerade_as_nightly_cargo(&["package --message-format"])` is the key test harness hook for unstable-feature gating. It simulates nightly Cargo with the specific unstable capability enabled.
- `str!` output matchers are used with `.is_json().against_jsonlines()` for JSON-mode assertions, showing that the stdout contract is treated as structured machine output rather than loose text.
- The JSON payload itself is the main data structure under test: an array of package objects, each with an `id` and a `files` map whose entries include `kind` and, when available, `path`.

## Control flow
The file progresses from gating to output-shape validation:
1. `gated` runs `cargo package --list --message-format json` without `-Z unstable-options` and expects the unstable-feature error plus the tracking issue reference.
2. `requires_list` enables unstable options but omits `--list`, expecting clap-style argument validation that makes `--list` mandatory for message formatting.
3. `human` verifies the plain list output for `--message-format human`, which should match ordinary package listing with no stderr noise.
4. `single_package` validates JSON output for a single crate, first when `Cargo.lock` is generated implicitly and then after an explicit `generate-lockfile`, proving that the `files` map changes to include the source path for an existing lockfile.
5. `workspace` repeats the JSON validation for a workspace, checking that stdout contains one object per package member and that both members reference the shared workspace lockfile correctly before and after explicit lockfile generation.

The tests use minimal manifests with metadata fields like `license`, `description`, and `documentation` so packaging metadata warnings do not obscure the message-format assertions.

## Dependencies
- `crate::prelude::*` for the Cargo test harness.
- `cargo_test_support::project` for fixture creation.
- `cargo_test_support::str` for stdout/stderr matching and JSON comparison helpers.

## Integration points
- Integrates directly with Cargo's unstable-option gating mechanism via nightly masquerading and `-Z unstable-options`.
- Connects package listing with machine-readable tooling expectations by asserting the exact JSON schema emitted by `cargo package --list --message-format json`.
- Integrates workspace packaging metadata with shared lockfile behavior, since workspace members emit per-package file maps but may point at a single workspace `Cargo.lock`.

## Risks
- The JSON schema is asserted very tightly. Any field rename, ordering change that escapes the JSON matcher's normalization rules, or change in whether `path` is present for generated files will break these tests.
- The unstable gating text includes a GitHub issue reference, so a policy change around unstable messaging would require synchronized test updates.
- The `requires_list` case depends on command-line parser output and usage text, which is often more brittle than semantic behavior.

## Test/build signals
- Success is indicated by empty stderr plus either the expected plain file list or JSON payload on stdout.
- Failure cases distinguish two classes of signals: unstable-feature gating returns status `101`, while argument-validation failure for missing `--list` returns status `1`.
- JSON-mode tests verify both content and shape, including file `kind` values such as `generate` and `copy`, package `id` formatting, and whether `Cargo.lock` has an associated `path`.
