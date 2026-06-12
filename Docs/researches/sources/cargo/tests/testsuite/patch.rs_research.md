# Research: sources/cargo/tests/testsuite/patch.rs

## Purpose
This file is Cargo's regression suite for `[patch]` source replacement. It verifies that patch entries from manifests, config files, and CLI config override the intended source, participate correctly in version resolution, and update lockfiles without corrupting the dependency graph. The coverage is broad: local path patches, git patches, alternate registries, prereleases, virtual workspaces, path-bases integration, and error reporting for malformed or ambiguous patch definitions.

## Important APIs/Data Structures
- `#[cargo_test]` marks each scenario as an isolated integration test in Cargo's custom harness.
- `cargo_test_support::registry::Package` publishes synthetic crates into the dummy registry or alternate registry and drives most resolver scenarios.
- `cargo_test_support::git` builds local git repositories and returns URLs/revisions used in git patch tests.
- `cargo_test_support::project()` creates temporary workspaces, manifests, config files, and sources for each test.
- `p.cargo(...)` constructs a Cargo command and supports assertions like `.with_status(...)`, `.with_stderr_data(...)`, `.masquerade_as_nightly_cargo(...)`, and `.arg_line(...)`.
- Lockfile checks use `p.read_lockfile()` plus `toml::from_str::<toml::Table>` to inspect `patch.unused` bookkeeping.

## Control Flow
Most tests follow the same pattern: seed one or more registries or repos, build a synthetic project, run a Cargo command, and assert on stderr/stdout plus lockfile state. The early tests validate basic replacement and precedence: manifest patches, config patches, relative config patches, and config-over-manifest precedence. The middle of the file focuses on selection semantics: unused patches, version preference, adding/removing patches after a lockfile exists, feature fields that should be ignored in patch definitions, minor/major upgrades, transitive usage, duplicate matching versions, and conflicts when multiple patches resolve to the same package/version. The later tests cover edge and maintenance cases: updating a previously unused patch, preserving unrelated sources during patch-driven updates, alternate-registry patches, old git-lockfile compatibility, prerelease mismatch behavior, lockfile stability when patched crates re-export newer major versions, and use of unstable `path-bases` syntax inside both real and virtual manifests.

## Dependencies
- `crate::prelude::*` supplies the shared test harness traits and helpers.
- `std::fs` is used for direct lockfile/file manipulation in tests such as patch removal and backup/restore flows.
- `cargo_test_support::paths` helps build deterministic filesystem and git-repo locations.
- Dummy registry and alternate registry infrastructure are required for most resolver assertions.
- Nightly-only behavior is exercised through `masquerade_as_nightly_cargo` for unstable features like `path-bases`, `gitoxide`, `git=shallow-deps`, and `sbom`-adjacent flows in related suites.

## Integration Points
- Cargo's resolver: version matching, semver preference, prerelease handling, and conflict diagnostics.
- Source replacement layer: mapping `crates-io` or git URLs to path/git/registry replacements.
- Config loading: manifest `[patch]`, `.cargo/config.toml`, CLI `--config`, and environment-variable non-support.
- Lockfile maintenance: unused patch metadata, upgrade/downgrade entries, old lockfile compatibility, and idempotent rebuilds.
- Workspace semantics: virtual manifests, partial workspace builds, and patched crates shared across multiple members.

## Risks
- This file is very broad, so behavior changes in resolver ordering or diagnostic formatting can break many tests at once.
- Several scenarios assert exact warning/help text; those are high-churn surfaces when Cargo improves UX.
- Patch resolution has many corner cases around duplicate versions, alternate registries, and prereleases; regressions can silently produce wrong graphs rather than obvious build failures.
- Lockfile update tests encode subtle invariants: a fix in one path can accidentally update the wrong source or erase `patch.unused` data incorrectly.
- `path-bases` and old git-lockfile compatibility cover unstable or legacy behavior, which tends to rot if not kept in sync with newer code paths.

## Test/Build Signals
- Success-path tests usually assert a single initial resolve followed by a no-op second `check`, which signals resolver and fingerprint stability.
- Failure-path tests look for specific parse errors, ambiguity diagnostics, version mismatch notes, and targeted help text.
- Lockfile-oriented tests inspect `Cargo.lock` contents directly to ensure `patch.unused` entries appear or disappear when expected.
- Git tests assert repository update messages and selected revisions, which indirectly verifies source canonicalization and lock preservation.
- Workspace and virtual-manifest cases confirm patched crates compile from the expected path or source URL rather than the registry copy.
