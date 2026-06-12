# Research: sources/cargo/tests/testsuite/lints/unused_workspace_dependencies.rs

## Purpose
This file tests the workspace-level `cargo::unused_workspace_dependencies` lint. It verifies that Cargo can detect entries in `[workspace.dependencies]` that are never inherited by any member, while still distinguishing those from member-local dependency warnings.

## Important APIs and Data Structures
The test uses `Package::new(...).publish()` to seed registry packages, `project()` to build a two-member workspace, and `str!` snapshot assertions for stderr. The manifest structure is the key data shape: `[workspace.dependencies]`, `[workspace.lints.cargo]`, member manifests with `.workspace = true`, and a member-local dependency that is deliberately not inherited.

## Control Flow
The single test publishes all named crates, writes a workspace root and one member, enables the lint at workspace scope, and runs `cargo fetch -Zcargo-lints` under nightly masquerading. Expected stderr shows two root-manifest warnings for `unused` and `not-inherited`, then a separate member-manifest `unused dependency` warning for `build-dep.workspace = true` in `bar`.

## Dependencies
This file depends on the testsuite prelude plus `cargo_test_support::project`, `cargo_test_support::registry::Package`, and nightly `cargo-lints`. It also implicitly depends on Cargo's workspace inheritance logic because the assertion only makes sense if inherited and non-inherited dependencies are tracked separately.

## Integration Points
The test ties together workspace manifest inheritance, member lint inheritance via `[lints] workspace = true`, and the fetch/resolution path that loads dependency metadata. It validates that workspace-level linting and package-level linting can fire in the same command without collapsing into one diagnostic stream.

## Risks
The warning set depends on exact inheritance rules, target filtering for `cfg(false)` entries, and whether build/dev dependencies count as use sites. Any change to workspace dependency accounting, or to whether non-inherited entries are considered "unused workspace dependencies" versus just ignored configuration, will change this test.

## Test/Build Signals
Success is a stderr snapshot containing two `unused workspace dependency` warnings at the root, one `unused dependency` warning in the member manifest, and normal index/locking/download activity. The test is also a signal that linting happens before or alongside fetch, not only after compilation.
