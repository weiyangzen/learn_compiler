# Research: sources/cargo/src/cargo/ops/cargo_update.rs

## Purpose
Implements lockfile regeneration and update behavior, plus manifest-upgrade support for breaking dependency updates. The file owns package-diff reporting, precise/recursive update semantics, unchanged-behind-latest hints, and MSRV-aware status annotations.

## Important APIs/Data Structures
- `UpdateOptions` configures requested package updates, `--precise`, recursion, dry-run mode, and workspace behavior.
- `UpgradeMap` records direct dependency upgrades for later manifest rewriting.
- `PackageChange`, `PackageChangeKind`, and `PackageDiff` model lockfile diffs and user-facing status lines.
- Major public APIs: `generate_lockfile`, `update_lockfile`, `print_lockfile_changes`, `upgrade_manifests`, `write_manifest_upgrades`.

## Control Flow
`update_lockfile` validates option combinations, acquires the package cache lock, loads or synthesizes a previous resolve, builds a `to_avoid` set based on requested packages, recursive mode, workspace-member exceptions, and unused patches, and then calls `resolve_with_previous` with a keep-filter that allows only the targeted packages and sources to change. It reports differences through `print_lockfile_updates` and either writes or dry-runs the new lockfile.

`generate_lockfile` is the no-previous-resolve path and delegates reporting to `print_lockfile_changes`. The reporting helpers build `PackageChange` maps from resolve diffs, annotate them with required Rust versions, optionally query the registry for alternative versions, and print “Adding/Updating/Downgrading/Removing/Unchanged” status lines with latest-version or MSRV notes. `upgrade_manifests` walks workspace members, uses `upgrade_dependency` to find caret-compatible breaking upgrades in registries, and returns an `UpgradeMap`; `write_manifest_upgrades` then mutates matching manifest dependency tables and persists them unless in dry-run mode.

## Dependencies
- Resolver/registry stack: `PackageRegistry`, `Resolve`, `resolve_with_previous`, `load_pkg_lockfile`, `write_pkg_lockfile`.
- Mutable manifest editing: `LocalManifest`, dependency TOML mutation helpers, `upgrade_requirement`.
- Versioning/model types: `PackageId`, `PackageIdSpec`, `SourceId`, `Version`, `VersionReq`, `PartialVersion`.
- Supporting crates: `indexmap`, `itertools`, `semver`, tracing, terminal styling.

## Integration Points
- Central backend for `cargo update` and related lockfile-maintenance flows.
- Shares package cache locking with install and registry operations because it may refresh indexes and sources.
- Bridges lockfile updates and manifest rewriting for `--breaking` style workflows.
- Uses workspace MSRV information to annotate package changes with compatibility hints.

## Risks
- The `to_avoid`/keep-filter logic is subtle, especially around non-registry sources, workspace members, precise updates, and unused patches.
- Manifest-upgrade logic intentionally skips renamed, non-registry, non-caret, and complex comparator cases; users may expect broader rewriting than it performs.
- Package-diff inference treats one-added/one-removed as an upgrade/downgrade guess, which is pragmatic but not a proof of causal replacement.
- Reporting behavior changes with verbosity, MSRV settings, and publish-time resolution rules, so tests need to pin multiple output modes.

## Test/Build Signals
Successful resolution and lockfile writes are the main build signals. User-visible status lines expose package additions, removals, upgrades, downgrades, newer available versions, and Rust-version incompatibilities; dry-run mode exercises the full diff/report path without persisting the lockfile or manifest edits.
