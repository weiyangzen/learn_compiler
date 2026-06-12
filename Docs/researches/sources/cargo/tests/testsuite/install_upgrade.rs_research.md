# Research: sources/cargo/tests/testsuite/install_upgrade.rs

## Purpose
This file specializes in upgrade and replacement behavior for `cargo install`. It verifies when Cargo should ignore an already-installed package, rebuild it, replace it, sync tracker formats, remove orphaned executables, and distinguish changes in version, source, features, target, or selected binaries.

## Important APIs/Data Structures
- `pkg_maybe_yanked` and `pkg`: registry publication helpers that optionally mark a version as yanked.
- `v1_path`, `v2_path`, `load_crates1`, `load_crates2`: helpers for reading Cargo's legacy `.crates.toml` and newer `.crates2.json` trackers.
- `installed_exe` and `installed_process`: helpers for locating and safely executing installed binaries; `installed_process` renames the executable to a unique path before launch so Windows replacement checks stay reliable.
- `validate_trackers(name, version, bins)`: core invariant checker that compares v1 and v2 tracker contents and verifies expected installed binaries.
- `Execs`, `PackageId`, `process`, `paths`, `git`, `project`, and registry helpers from the Cargo test-support stack.

## Control Flow
The file begins by defining tracker and executable helpers, then runs focused upgrade scenarios.
- `registry_upgrade`, `upgrade_force`, and `already_installed_exact_does_not_update` establish the basic state machine: install, ignore if identical, replace if newer or forced, and honor exact version requests.
- `path_is_always_dirty`, `change_features_rebuilds`, `change_profile_rebuilds`, `change_target_rebuilds`, and `change_bin_sets_rebuilds` verify that local install metadata includes more than just package version; changing inputs must trigger rebuild/replacement.
- Conflict tests (`fails_for_conflicts_unknown`, `fails_for_conflicts_known`, `supports_multiple_binary_names`) validate duplicate-binary detection and multi-bin tracking.
- `v1_already_installed_fresh`, `v1_already_installed_dirty`, `forwards_compatible`, and `v2_syncs` focus on migration and compatibility between old and new install trackers.
- Later tests cover source changes (`upgrade_git`, `switch_sources`), combined reporting across installed/ignored/replaced packages (`multiple_report`), no-tracker mode, orphan deletion when executable sets shrink, yank-state refresh, and partial multi-package installs.

## Dependencies
- Standard library: `BTreeSet`, `env`, `fs`, `PathBuf`, atomics for unique executable names.
- Cargo internals via `cargo::core::PackageId`.
- Cargo test support for registry, git, fixture projects, spawned processes, and install helpers.
- `toml` and `serde_json` are used indirectly through helper parsing and mutation of tracker files.

## Integration Points
- Connects directly to Cargo's install state persistence layer by reading and comparing `.crates.toml` and `.crates2.json`.
- Validates source-specific install behavior for registry packages, path packages, and git repositories.
- Exercises Cargo's decision logic for whether an installed package is fresh, dirty, conflicting, or replaceable.
- Confirms that user-visible install summaries remain aligned with actual filesystem and tracker mutations.

## Risks
- Tracker compatibility is a major maintenance risk. The file encodes assumptions about v1/v2 synchronization and preservation of unknown fields in `.crates2.json`.
- The safe-execution rename trick in `installed_process` is necessary because concurrent test execution can leave file descriptors open; changing this helper can introduce flaky Windows and Linux failures.
- Upgrade decisions depend on many dimensions beyond version. New metadata inputs could accidentally bypass reinstall logic if not threaded into Cargo's freshness key.
- Multi-package summary output can regress independently of actual install correctness because several tests assert exact reporting strings.

## Test/Build Signals
- Strong signals come from `validate_trackers`, which checks both tracker formats and the exact bin set for a package.
- Installed binaries are executed to verify that the active source/version really changed, not merely the metadata.
- Error paths assert exact conflict and yanked-package diagnostics.
- Success cases distinguish `[INSTALLED]`, `[REPLACED]`, `[IGNORED]`, and `[REMOVING]` messages, making reporting behavior part of the contract.
