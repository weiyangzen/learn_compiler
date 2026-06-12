# Research: sources/cargo/src/bin/cargo/commands/update.rs

## Purpose
This file implements `cargo update`, including package-targeted lockfile updates, exact-version updates, recursive updates, and the unstable manifest-upgrade path for SemVer-breaking upgrades.

## Important APIs/data structures
The main APIs are `cli()` and `exec`. `UpdateOptions` is the central structure, carrying recursion, exact version, package list, dry-run mode, workspace-only selection, and `GlobalContext`.

## Control flow
`exec` loads the workspace, optionally prints available packages, chooses between the hidden legacy `package` flag and the current `package2` positional group, validates package names against mistaken `+toolchain` usage, builds `UpdateOptions`, and either runs the unstable `--breaking` manifest-upgrade flow or the standard `ops::update_lockfile` flow.

## Dependencies
It depends on `cargo::ops::{self, UpdateOptions}`, workspace helpers, and package-listing utilities. The breaking-update branch additionally uses `upgrade_manifests`, `resolve_ws`, and `write_manifest_upgrades`.

## Integration points
This command integrates both with lockfile resolution and, under `--breaking`, with manifest rewriting. That makes it one of the few commands whose unstable path mutates manifests first and then resolves the workspace again.

## Risks
The `--breaking` branch is high-impact because it can rewrite manifests and is only unstable-gated. The dual `package`/`package2` parsing path also exists for compatibility and is easy to mishandle if clap wiring changes.

## Test/build signals
There are no local tests. The main local signals are the stability gate for `--breaking`, the warning/error path for mistaken toolchain syntax, and the explicit dry-run handling in the manifest-upgrade flow.
