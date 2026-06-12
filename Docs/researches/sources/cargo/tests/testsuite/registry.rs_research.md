# Research: sources/cargo/tests/testsuite/registry.rs

## Purpose
This file is Cargo's broad regression suite for registry-backed dependency resolution, download/unpack behavior, lockfile reuse, sparse index HTTP behavior, and registry-specific error reporting. It mixes "normal path" checks such as `simple_*`, `deps_*`, and update/lockfile cases with a long tail of correctness and hardening regressions around yanks, checksum failures, source replacement messages, HTTP retries, malformed index entries, permissions, unpack markers, and tar/symlink safety.

## Important APIs/data structures
- `RegistryBuilder`, `TestRegistry`, `Package`, `Dependency`, `Response`, and `registry_path` from `cargo_test_support::registry` are the core test fixtures. `RegistryBuilder` configures HTTP or git-style indexes plus custom responders; `Package` publishes index entries and archives; `Response` injects low-level HTTP failures.
- `project()` and `basic_manifest()` build synthetic Cargo projects under the test harness. Most tests create a fresh package graph, then drive Cargo via `p.cargo(...)`.
- `IntoData`, `str![[...]]`, `with_stderr_data`, `with_stdout_data`, and `with_status` from the testsuite prelude form the assertion layer for normalized command output.
- `cargo_process(...)` is used for top-level CLI invocations that are not naturally tied to a temporary project, such as direct `cargo install --index ...` protocol validation.
- `SourceId::for_registry(...)`, `assert_deterministic_mtime(...)`, `remove_dir_all(...)`, `File`, `fs`, `Path`, `PathBuf`, `Arc<Mutex<_>>`, and `git2::Repository` appear in focused tests that inspect on-disk registry state, collect request traces, or mutate the fake index directly.

## Control flow
- The file starts with shared setup helpers. `setup_http()` constructs an HTTP sparse registry, while pairs like `simple_http/simple_git`, `deps_http/deps_git`, and similar wrappers funnel into a shared helper that actually builds the project, publishes packages, invokes Cargo, and compares expected output.
- Most early helpers follow the same pattern: create a project, publish some `Package` fixtures, run `cargo check`/`build`/`fetch`/`update`, then optionally mutate the registry and rerun Cargo to prove cache reuse, lockfile pinning, or updated resolution behavior.
- Middle sections cover solver and packaging edge cases: nonexistent crates, case and hyphen variants, version mismatches, bad checksums, path dependencies during packaging, yank semantics, lockfile behavior across updates, dependency graph changes, and registry update behavior after publishing new versions.
- Later sections move into infrastructure-level regressions: sparse retry behavior, downloader retry behavior, 429/503 handling, deleting or corrupting cached index entries, unknown index versions, registry auth error wording, header redaction/debug output, unpack marker recovery, mode/umask handling, semver metadata matching, builtin source replacement messaging, deterministic mtimes, and tar unpack safety against symlink/directory abuse.
- Several tests deliberately mutate the fake registry cache or index after an initial successful run, for example deleting registry directories, rewriting `.cargo-ok`, forcing read-only files, creating malformed archives, or intercepting HTTP requests with custom responders. Those are used to exercise recovery paths rather than just fresh-resolution paths.

## Dependencies
- Internal test harness dependencies: `crate::prelude::*` and `crate::utils::cargo_process`.
- Cargo internals under observation: `cargo::core::SourceId`, `cargo::util::hex`, and `cargo::util::get_umask()` in platform-specific assertions.
- Test support crates: `cargo_test_support`, `cargo_util`, `git2`, `glob`, `tempfile`, and standard library filesystem/concurrency primitives.
- The file also depends heavily on the registry test server abstraction supporting both git-index and sparse HTTP-index code paths; many tests intentionally provide separate expectations for those paths.

## Integration points
- Exercises Cargo's dependency resolver against registry metadata, especially version selection, yanked versions, semver metadata, and backtracking.
- Exercises fetch and unpack pipelines, including checksum verification, retry logic, sparse index downloads, crate archive downloads, unpack marker handling, file permission normalization, and symlink safety.
- Exercises lockfile and update behavior, especially when registry state changes after a project has already resolved successfully.
- Exercises user-facing CLI diagnostics for registry-related failures: missing crate suggestions, builtin source replacement wording, auth/token guidance, debug headers from failed HTTP responses, and sparse protocol argument validation.
- Touches registry cache layout in `~/.cargo/registry`, so these tests verify not just command output but the on-disk contract Cargo maintains for fetched sources and indexes.

## Risks
- This file is highly coupled to exact user-facing stderr. Small wording changes in Cargo, sparse index logging, retry counts, or lock/update notes can break many tests at once.
- Shared helper functions reduce duplication, but they also make it easy to accidentally change semantics across both HTTP and git index modes if a helper is edited incautiously.
- Many tests depend on implementation details of registry cache layout and marker files such as `.cargo-ok`; refactors in unpack logic or cache location rules can cause broad fallout.
- The security-oriented unpack tests are easy to regress because they validate negative behavior: Cargo must refuse malicious tar layouts without damaging unrelated filesystem targets.
- Platform sensitivity is present. Some tests are Unix-only or ignore Windows because permissions and attribute handling differ.

## Test/build signals
- Positive signals are repeated successful `cargo check`, `build`, `fetch`, `update`, `package`, and `publish` runs against synthetic registries, often with a second invocation proving cache reuse or lockfile stability.
- Failure signals are explicit stderr snapshots for solver failures, checksum mismatches, auth/protocol errors, malformed index data, unpack failures, and ambiguous updates.
- On-disk validation signals include existence of `CACHEDIR.TAG`, deterministic mtimes for generated files, expected permissions after unpack, restored `.cargo-ok` contents, and preservation of external directory permissions in the symlink-smuggling regression.
- Network-path validation signals include captured 404 permutations, retry output for 503/429 cases, and custom `Response` injection for index and download endpoints.
