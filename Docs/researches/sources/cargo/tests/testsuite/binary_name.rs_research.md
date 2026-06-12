# Research: sources/cargo/tests/testsuite/binary_name.rs

## Purpose

This file tests Cargo's unstable `different-binary-name` feature, which lets a package declare a logical binary target name separately from the produced executable filename. The suite checks feature gating, build artifacts, fingerprinting, clean/install behavior, runtime environment variables, JSON message output, and path handling inside workspace members.

## Important APIs and Data Structures

- `#[cargo_test]` marks each feature scenario.
- `project()` builds fixture packages and workspaces with `[[bin]] filename = ...` entries in `Cargo.toml`.
- `.masquerade_as_nightly_cargo(&["different-binary-name"])` is central: it simulates nightly Cargo with the unstable feature enabled for commands that should accept the manifest.
- `p.bin(...)` resolves the expected executable path so tests can assert whether `foo` or `007bar` exists.
- `p.read_file(...)` is used to inspect the generated dep-info file and confirm the renamed executable propagates into dependency metadata.
- Install helpers `assert_has_installed_exe`, `assert_has_not_installed_exe`, and `paths::cargo_home()` verify install/uninstall integration.
- `is_nightly()` gates the benchmark-style workspace-member check for `--bench`, and `str!(...).is_json().against_jsonlines()` validates machine-readable message output.

## Control Flow

1. `gated()` constructs a manifest that uses `filename = "007bar"` without opting into the unstable feature and verifies Cargo rejects it with the feature-gate error.
2. `binary_name1()` enables the feature, builds the package, and then validates the produced executable name, dep-info contents, fingerprint freshness on a second build, and `cargo clean -p` cleanup behavior.
3. `binary_name2()` expands coverage to runtime-facing commands: `cargo test`, `cargo run`, `cargo install`, and `cargo uninstall`, all of which must use the renamed executable correctly.
4. `check_env_vars()` verifies that Cargo propagates the filename override into compile-time environment variables such as `CARGO_BIN_NAME` and `CARGO_BIN_EXE_007bar`.
5. `check_msg_format_json()` ensures `--message-format=json` reports the renamed executable in machine-readable compiler-artifact messages.
6. `targets_with_relative_path_in_workspace_members()` exercises a workspace member that uses explicit relative paths for build script, bin, lib, example, test, and bench targets; it checks that diagnostics resolve those relative paths correctly both with default auto-discovery and after auto-discovery is explicitly disabled.

## Dependencies

- `crate::prelude::*` and `cargo_test_support` modules for project setup and assertions.
- Install/path helpers from `cargo_test_support::install` and `cargo_test_support::paths`.
- Nightly-feature simulation through `.masquerade_as_nightly_cargo(...)`.
- Cargo commands under test: `build`, `clean`, `run`, `test`, `install`, `uninstall`, and `check --message-format=json`.

## Integration Points

- Manifest feature gating: the file validates that Cargo requires `cargo-features = ["different-binary-name"]` before accepting `filename`.
- Artifact naming: build outputs, dep-info files, and JSON compiler-artifact messages must all reflect the overridden filename.
- Command execution and installation flows: `run`, `test`, `install`, and `uninstall` must follow the produced executable name instead of the logical target name.
- Environment propagation: compile-time variables exposed to main binaries and integration tests must use the overridden filename consistently.
- Workspace target path resolution: the final test ties the feature area back into Cargo's broader target-path bookkeeping for member packages using relative paths.

## Risks

- Because the feature is unstable, both manifest syntax and user-facing diagnostics are more likely to change than stabilized Cargo behavior.
- The tests span multiple subsystems at once: manifest parsing, artifact naming, dep-info generation, install paths, environment variables, and JSON output. A regression in any one of those can fail the suite.
- Install/uninstall assertions depend on the test harness's synthetic Cargo home layout, so path-contract changes can produce non-obvious failures.
- The workspace-relative-path test mixes feature behavior with target-path diagnostics, which broadens coverage but also increases coupling to unrelated path-resolution refactors.

## Test/Build Signals

- The feature gate is signaled by a manifest parse failure that explicitly requires `different-binary-name`.
- Successful feature-enabled builds are signaled by the absence of `foo` and the presence of the renamed executable, dep-info file, and fresh-build output on rebuild.
- Runtime success signals include `cargo run` printing the expected program output and `cargo test` succeeding while referencing the logical target in test-run messages.
- Install signals are the presence and later removal of `007bar` under Cargo home rather than `foo`.
- JSON-output and environment-variable tests are key machine-facing signals that Cargo has propagated the renamed binary identity consistently beyond just the on-disk executable name.
