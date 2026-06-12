# Research: sources/cargo/tests/testsuite/git_gc.rs

## Purpose
This file verifies that Cargo consolidates excessive git packfiles in cached repositories and that the cleanup path behaves correctly both with and without a `git` executable available in `PATH`. The focus is registry index maintenance rather than dependency correctness.

## Important APIs/data structures
`find_index()` locates the single registry index checkout under `~/.cargo/registry/index` and returns its path. `run_test(path_env)` is the main scenario driver: it creates a simple package, publishes a registry crate, opens both the fetched registry index and a scratch git repository with `git2::Repository`, and repeatedly fetches from the scratch repo into the index to manufacture many packfiles.

The logic uses `Url::from_file_path`, `git::commit`, and raw directory counts under `.git/objects/pack` to measure before/after state. The `__CARGO_PACKFILE_LIMIT` environment variable forces Cargo to pass a low `gc.autoPackLimit` threshold to git gc so consolidation happens deterministically in test conditions.

## Control flow
`run_test()` first forces Cargo to fetch the registry index via `cargo check`. It then initializes a local repo and repeatedly fetches from it into the registry index `N=50` times, generating more than fifty packfiles. After publishing a new package version, it counts packfiles, runs `cargo update` with tracing and the low packfile limit, and counts again. The core assertion is that the post-update count is lower than the pre-update count.

`use_git_gc()` executes the normal path when a git binary is available. `avoid_using_git()` removes the discovered `git` executable from `PATH` and reruns the same scenario unless Cargo is using gitoxide for file transport, in which case the test exits early because that combination is currently unsupported.

## Dependencies
The module uses std environment/path types, `git2`, `url`, Cargo's test prelude, and `cargo_test_support` helpers for projects, publishing, git commits, backend detection, and Cargo home paths. It depends on the on-disk layout of Cargo's registry index checkout and on git's packfile storage conventions.

## Integration points
This is a cross-cutting test between Cargo's registry update flow and its maintenance step that invokes or emulates git garbage collection. It touches environment handling (`PATH`, `__CARGO_PACKFILE_LIMIT`, `CARGO_LOG`), registry publishing, and backend selection logic. The file also reuses `find_index()` from outside modules such as `git_shallow.rs`, so it serves as a small shared test utility in addition to being a testsuite.

## Risks
The scenario assumes a single index directory and relies on packfile count as a proxy for successful cleanup. Changes in index layout, fetch strategy, or garbage-collection implementation could invalidate the heuristic. The no-`git` case is backend-sensitive and already contains a skip path, which indicates this area is not uniformly supported across transports.

## Test/build signals
The primary signal is the packfile count dropping after `cargo update`. Supporting signals are successful dependency resolution, successful registry publication, and lack of process failure when `PATH` is manipulated. Trace logging is enabled but not snapshot-asserted; the hard behavioral contract is the filesystem delta in `.git/objects/pack`.
