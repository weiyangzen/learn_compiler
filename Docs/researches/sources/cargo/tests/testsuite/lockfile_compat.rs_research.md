# Research: sources/cargo/tests/testsuite/lockfile_compat.rs

## Purpose
This file is Cargo's compatibility suite for old and future `Cargo.lock` formats. It verifies upgrade behavior from v1/v2/v3 lockfiles, checksum validation rules, preservation under `--locked`, mixed-source edge cases, git source encoding differences between v3 and v4, rejection of future versions, and lockfile version selection driven by `rust-version` MSRV.

## Important APIs and Data Structures
The file uses `project()`, `Package::new(...).publish()`, `git::new`/`git::new_repo`, and `assert_e2e()` to compare generated lockfiles. Important helpers include `oldest_lockfile_still_works_with_command`, git-ref builders `create_branch` and `create_tag`, URL-encoding exercisers `v3_and_git_url_encoded` and `v4_and_git_url_encoded`, and the `with_msrv` matrix that infers lockfile version from parsed TOML plus checksum presence.

## Control Flow
The suite starts by upgrading very old lockfiles and preserving them when `--locked` forbids mutation. It then drills into checksum policy: unknown metadata checksums are discarded during rewrite, wrong checksums error, `<none>` errors when Cargo can now compute a checksum, and listed checksums error when the source type cannot be checksummed. Mid-file tests pin the current default format, preserve old formats when no rewrite is needed, handle path and registry crates with the same name/version, and validate error text for malformed locked versions. The later sections focus on git URL encoding differences between lockfile v3 and v4 and end with the MSRV matrix proving which lockfile version Cargo should emit for different `rust-version` values and preexisting lockfiles.

## Dependencies
This file depends on the testsuite prelude, `cargo_test_support::compare::assert_e2e`, registry and git support helpers, `basic_manifest`/`basic_lib_manifest`, and `git2` for branch/tag manipulation. It also relies heavily on lockfile parsing and serialization internals in Cargo.

## Integration Points
This suite exercises the junction between dependency resolution, source identity, checksum verification, lockfile serialization, git source URL normalization, and manifest MSRV interpretation. It is one of the strongest integration signals that Cargo can read old state, preserve compatibility when required, and migrate formats only when policy allows.

## Risks
This is a high-risk compatibility surface. Small serialization changes, checksum-policy relaxations, or source-ID normalization changes can silently damage reproducibility, so failures here often indicate meaningful regressions. The git v3/v4 encoding cases are especially subtle because they encode historical behavior, not just current correctness.

## Test/Build Signals
Signals include exact lockfile file-content comparisons, targeted status-101 checksum and version errors, and repeated `fetch`/`check` runs that prove whether Cargo rewrites, preserves, or unnecessarily reclones git repositories. The MSRV loop is the key policy signal for default emitted version selection.
