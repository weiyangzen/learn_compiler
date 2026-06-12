# Research: sources/cargo/tests/testsuite/global_cache_tracker.rs

## Purpose
This is the main behavioral specification for Cargo's global cache tracking and garbage collection system. It covers timestamp tracking, automatic cleaning frequency, explicit `cargo clean gc` semantics, size-based eviction, git vs registry caches, lock coordination, schema compatibility, missing-file recovery, and resilience to malformed cache contents.

## Important APIs/data structures
The core production types under test are `cargo::core::global_cache_tracker::GlobalCacheTracker` and `DeferredGlobalLastUse`, accessed through a `GlobalContext` created by `GlobalContextBuilder`. Helper functions such as `days_ago_unix()` and `months_ago_unix()` drive the hidden `__CARGO_TEST_LAST_USE_NOW` clock override so tests can simulate aging. `populate_cache()` directly seeds registry cache/src directories and tracker rows with chosen sizes and timestamps for deterministic size-threshold tests.

The file also defines directory-inspection helpers like `get_registry_names`, `get_index_names`, `get_git_db_names`, and `get_git_checkout_names`, plus `rustup_cargo()` for executing a stable cargo proxy from the real `CARGO_HOME`. These helpers let tests compare tracker metadata against the actual filesystem.

## Control flow
The early tests establish baseline behavior: unstable gating of `cargo clean gc`, implicit source marking when crates/checkouts are used, default auto-gc aging rules, opt-in config support, and frequency controls. From there the module branches into targeted scenarios for index cleanup, git checkout/db cleanup, command coverage, and last-use updates.

The middle section stresses explicit cleaning operations. It validates dry-run output, default removal output, tracked file sizes, `--max-crate-size`, `--max-src-size`, `--max-download-size`, git age and size thresholds, and how untracked legacy data gets backfilled into the database. Several helpers purposely remove files or entire directories to prove that cleaning can reconcile tracker state with missing on-disk data.

The later section checks concurrency and compatibility boundaries. `package_cache_lock_during_build()` uses a blocking build script plus child processes to verify shared vs mutation lock behavior. Other tests cover read-only cache homes, offline suppression of auto-gc, forward/backward compatibility with older Cargo database schemas, tolerance of future schema versions, and resilience to unexpected files under `.cargo/registry` and `.cargo/git`.

## Dependencies
This module depends on Cargo internals (`GlobalContext`, `GlobalCacheTracker`, cache lock APIs), Cargo test-support helpers for projects, registries, git repos, process control, retries, output assertions, and path utilities, plus external crates such as `itertools`, `glob`, `rusqlite`, and `cargo_util`. It also uses std filesystem, time, and process primitives extensively.

## Integration points
The file exercises integration between user-visible Cargo commands (`check`, `fetch`, `update`, `tree`, `clean gc`), Cargo config (`cache.auto-clean-frequency`, `cache.global-clean.*`), internal SQLite bookkeeping, and actual directories under `CARGO_HOME`. It also checks interoperability with stable Cargo via `rustup`, ensuring the tracker database remains readable across versions and schema revisions.

## Risks
This is an unusually stateful test module. It assumes detailed cache directory layouts, exact cleanup orderings in some size tests, and stable wording for many stderr snapshots. Because it manipulates filesystem permissions, global timestamps, child processes, and sqlite schema versions, failures can come from race conditions or platform differences as much as from real regressions. The breadth of coverage means production changes in cleanup heuristics can require many coordinated snapshot updates.

## Test/build signals
Signals span filesystem assertions, tracker-row inspections under exclusive locks, stderr/stdout snapshots for `cargo clean gc`, child-process blocking behavior, and successful cross-version invocations through `rustup`. A passing run demonstrates that Cargo both records and consumes last-use metadata correctly, only performs cleanup when allowed, respects configured thresholds, and keeps the tracker synchronized with real cache contents.
