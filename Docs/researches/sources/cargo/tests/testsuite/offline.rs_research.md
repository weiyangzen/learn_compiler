# Research: sources/cargo/tests/testsuite/offline.rs

## Purpose
This file tests Cargo's `--offline` mode across registry dependencies, optional dependencies, git dependencies, patched dependencies, cached versions, lockfile creation, and update operations.

## Important APIs/Data Structures
- `Package::new(...).publish()`: seeds registry versions and transitive graphs.
- `RegistryBuilder` and `registry::init()`: create alternate registry backends, including sparse/http index variants.
- `git::new(...)`, `git2::Repository`, and revision IDs: create cached git dependency scenarios.
- `SourceId` plus cargo-home cache path manipulation: simulate missing transitive cache artifacts.
- `project()`, `main_file(...)`, and `p.change_file(...)`: mutate manifests between runs to test cache-sensitive behavior.
- `Execs` plus `.masquerade_as_nightly_cargo(...)`: covers shallow git/gitoxide offline paths.

## Control Flow
The file consists of targeted offline-mode scenarios. Early tests cover unused target dependencies, optional dependencies, path dependencies, and already-downloaded registry crates. Middle tests assert helpful failure messages when offline mode would need the network, including missing registry packages, uncached transitive crates, and HTTPS git sources. Helper functions such as `update_offline_not_cached` and `compile_offline_with_cached_git_dep` factor repeated patterns for sparse index, git index, and cached git revisions. Later tests verify optional-resolution failure behavior, `[patch.crates-io]` compatibility, offline update/downgrade flows against cached versions, and lockfile creation errors when combined with `--frozen` or `--locked`.

## Dependencies
- `crate::prelude::*`
- `cargo::core::SourceId`
- `cargo_test_support::{Execs, basic_manifest, git, main_file, paths, project, registry::{self, Package, RegistryBuilder}, str}`
- `git2` through helper calls in cached git tests

## Integration Points
This file exercises Cargo's resolver, registry index access, cargo-home cache layout, git source handling, sparse index support, patch resolution, update command behavior, and CLI combinations involving `--offline`, `--locked`, and `--frozen`.

## Risks
Offline behavior is full of cache-state assumptions, so these tests can be brittle if Cargo changes caching layout or diagnostics. The file also documents known imperfect behavior, such as optional dependency resolution still failing offline in some cases, which makes it both regression coverage and living specification for current limitations.

## Test/Build Signals
Signals include successful offline builds when inputs are cached or patched locally, exact failure text when network access would be required, stdout proving which cached version executed, and update output proving downgrade/upgrade behavior without index refresh. This is a high-signal suite for network-isolation correctness.
