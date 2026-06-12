# Research: sources/cargo/tests/testsuite/git_shallow.rs

## Purpose
This module is a compatibility matrix for Cargo's shallow git fetching features. It checks shallow dependency fetches, shallow registry-index fetches, transitions between shallow and complete repositories, backend interoperability across libgit2, gitoxide, and the git CLI, and recovery from interrupted shallow fetch state.

## Important APIs/data structures
Two enums define the test matrix. `Backend` abstracts the fetch implementation and provides CLI arguments plus the expected trace-log marker. `RepoMode` abstracts shallow vs complete repositories and maps to nightly feature flags for dependency or index fetching. `RepoMode::assert_index()` opens a `gix::Repository`, counts ancestors from `origin/HEAD`, and asserts both history depth and `is_shallow()` state.

Helper functions such as `fetch_dep_two_revs`, `fetch_shallow_dep_branch_and_rev`, `fetch_index_then_fetch`, and `fetch_shallow_dep_then_fetch_complete` encode reusable transition scenarios. Filesystem probes like `find_remote_index`, `find_bar_db`, and `find_lexicographically_first_bar_checkout` inspect Cargo's cache directories directly.

## Control flow
The file starts with shallow dependency cases. It creates git repos with multiple commits, builds projects that pin dependencies by `rev` or `branch`, enables nightly shallow flags, and verifies that Cargo can compile while only fetching the minimum history needed. These cases also assert that a single dependency source may satisfy multiple dependency declarations and remain shallow.

The next group tests mode/backend transitions. One family fetches the registry index with one backend and mode, publishes another crate version, then updates with a second backend and mode to confirm whether the local index stays shallow, becomes complete, or forks into a separate cache location. Another family does the same for git dependencies and checkout databases, asserting exact ancestry depth in both db clones and working checkouts.

Later tests focus on preservation and recovery behavior. `fetch_shallow_index_then_preserve_shallow()` ensures repeated shallow index fetches keep only depth-one history. `fetch_complete_index_then_shallow()` verifies shallow and complete indexes can coexist in separate directories. `fetch_shallow_index_then_abort_and_update()` simulates an aborted fetch by leaving a stale `shallow.lock`, then checks that Cargo reinitializes the repository instead of inheriting broken state.

## Dependencies
The module depends on `cargo_test_support` project, registry, and git helpers; `git2` for creating commits and branch references; `gix` for repository inspection; `glob` and `paths` for locating cache directories; and `find_index()` imported from `git_gc.rs`. It requires nightly masquerading for `gitoxide=fetch`, `git=shallow-deps`, and `git=shallow-index`.

## Integration points
This file exercises the seam between resolver/update logic and Cargo's cache layout for both registry indexes and git dependencies. It verifies that backend selection flags alter fetch behavior without breaking compilation, that cache naming reflects shallow vs complete mode, and that checkout creation respects prior db state. Because it asserts `CARGO_LOG` trace strings, it also verifies that backend dispatch took the expected path.

## Risks
The tests are tightly coupled to Cargo's cache naming and repository topology, including `-shallow` suffixes and the presence of `origin/HEAD` or `origin/master`. They also assume specific backend limitations, such as git2 losing shallow state when upgraded to complete and git CLI being unable to recover from stale shallow lock files. Any refactor in cache layout, branch naming, or shallow strategy could break many assertions simultaneously.

## Test/build signals
Signals come from three layers: successful `cargo check`/`fetch`/`update` runs, stderr trace markers showing the chosen backend, and direct repository inspection with `gix` to assert ancestry depth and `is_shallow()` status. The file also uses package publication and git commit counts as auxiliary evidence that updates traversed the expected history.
