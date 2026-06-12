# Research: sources/cargo/crates/xtask-bump-check/src/xtask.rs

## Purpose
Implements the real version-bump and semver-check workflow for changed workspace crates. It compares git revisions, determines changed published packages, checks whether versions were advanced relative to crates.io and release branches, and runs `cargo semver-checks`.

## Important APIs/Data Structures
Key functions are `cli`, `exec`, `global_context_configure`, `bump_check`, `get_base_commit`, `get_head_commit`, `get_referenced_commit`, `beta_and_stable_branch`, `changed`, `symmetric_diff`, `check_crates_io`, and `checkout_ws`. Important data structures include `HashMap<&str, &Package>` for changed members, arrays of excluded crate names, `git2::Commit`, and Cargo `Workspace`/`Registry` objects.

## Control Flow
`exec` configures the global Cargo context and enters `bump_check`. `bump_check` opens the repository, resolves base/head commits, optionally derives a comparison branch based on stable/beta release branches, computes changed published workspace members from a symmetric git diff, checks whether changed crate versions are already at least as large as crates.io releases, compares changed crates against a checked-out reference workspace to detect missing bumps, and aborts with a synthesized message if any crate needs a version increase. If version checks pass, it runs `cargo semver-checks` against the referenced commit when available and then against crates.io releases, with special exclusions for crates like `cargo`, `home`, and `cargo-util-terminal`.

## Dependencies
Uses Cargo internals for workspace and registry querying, `git2` for repository inspection and local cloning, `semver` for release-branch parsing, `futures` for blocking async registry queries, `clap` for CLI parsing, and `cargo_util::ProcessBuilder` for spawning semver checks.

## Integration Points
This tool integrates git history, Cargo workspace metadata, crates.io registry queries, branch naming conventions, and the external `cargo semver-checks` command. It also references Cargo's release process assumptions and `publish.py` crate exceptions.

## Risks
The implementation encodes several repository-specific assumptions: upstream branch names, remote release branch formats like `rust-1.*.0`, no point releases on old versions, and local clone/reset behavior under `target/`. If any of those conventions change, the tool can produce false positives or fail outright. It also performs a hard reset in a temporary clone, which is safe there but still worth understanding.

## Test/Build Signals
The only in-file unit check is `verify_cli`, but operationally the tool emits explicit shell status lines for base/head commits, comparison targets, and semver-check invocations. A nonzero exit is the expected failure signal when a changed crate lacks a version bump or semver checks fail.
