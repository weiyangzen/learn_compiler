# Research: sources/cargo/tests/testsuite/feature_unification.rs

## Purpose
This file is a focused test suite for Cargo's experimental `-Zfeature-unification` behavior. It validates two selectable policies exposed through `.cargo/config.toml` under `[resolver].feature-unification`: `"workspace"` and `"package"`. The tests verify whether feature requests from different workspace members unify across the workspace or stay isolated per package.

## Important APIs/data structures
- `project()`: Builds an isolated filesystem fixture with manifests, source files, and workspace layout.
- `Package::new(...).publish()`: Publishes mock registry crates used to exercise non-path dependency behavior.
- `p.cargo(...)`: Spawns Cargo commands against the synthetic project.
- `.arg("-Zfeature-unification")` and `.masquerade_as_nightly_cargo(&["feature-unification"])`: Enable the unstable feature gate for the command under test.
- `.with_stderr_data(...)`: Encodes the expected execution trace and acts as the assertion mechanism.
- Inline `#[cfg(feature = ...)] compile_error!(...)`: Turns feature-resolution mistakes into compile-time failures.

## Control flow
The file contains two independent `#[cargo_test]` cases.

`workspace_feature_unification` builds a workspace with members `common`, `a`, and `b`. Packages `a` and `b` each depend on `common` with different features (`a` vs `b`). The `common` crate intentionally fails unless both features are simultaneously enabled. The test runs `cargo check` against `common`, `a`, `b`, and the entire workspace with config `feature-unification = "workspace"`, expecting all commands to succeed once the unstable flag is enabled.

`package_feature_unification` sets `feature-unification = "package"` and creates both a path dependency (`common`) and a published registry crate (`outside`) with independent `a` and `b` features. The crate bodies fail if both features unify. It then checks packages individually and together, confirming that per-package resolution avoids cross-package feature union while still allowing the overall workspace build to finish successfully.

## Dependencies
- Internal test harness imports: `crate::prelude::*`, `crate::utils::cargo_process` (imported but unused in the shown content).
- `cargo_test_support::{basic_manifest, project, str}` for fixture setup and output matching.
- `cargo_test_support::registry::{Dependency, Package}` for mock registry publication.
- `cargo_test_support::compare::assert_e2e` is imported but not used in the visible tests.

## Integration points
- Exercises Cargo's resolver config parsing from `.cargo/config.toml`.
- Interacts with package selection flags such as `-p common`, `-p a`, and `-p a -p b`.
- Covers both path dependencies inside a workspace and external registry dependencies.
- Depends on nightly-gated behavior, so it is coupled to Cargo's unstable feature-unification implementation and the test harness's nightly masquerading support.

## Risks
- Coverage is narrow: only `"workspace"` and `"package"` modes are tested, and only through `cargo check`.
- The assertions rely on success/failure behavior from handcrafted `compile_error!` guards; they do not inspect resolver graphs directly.
- The workspace-mode test assumes the resolver v2 workspace setup is sufficient to trigger the intended unification semantics, so subtle graph or command-selection regressions could go undetected if they still produce the same compile outcome.
- Imports like `cargo_process` and `assert_e2e` suggest either planned expansion or residual coupling that may drift from the actual tests.

## Test/build signals
- Positive signals are explicit `[CHECKING]` and `[FINISHED]` stderr snapshots for each command.
- The registry-backed test expects lock/update/download activity on first use, confirming resolver interaction with the dummy registry.
- The core behavioral signal is compile success or failure from feature-gated `compile_error!` bodies, making this a direct build-time validation of resolver output.
