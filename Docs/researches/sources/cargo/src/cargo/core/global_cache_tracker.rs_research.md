# Research: sources/cargo/src/cargo/core/global_cache_tracker.rs

## Purpose
This file implements Cargo’s persistent tracking of global cache last-use information and the cleanup engine that uses that data. It manages a SQLite database, synchronizes the database with on-disk cache state, batches timestamp updates, and computes deletion sets for age- and size-based garbage collection.

## Important APIs/data structures
- Cache key structs: `RegistryIndex`, `RegistryCrate`, `RegistrySrc`, `GitDb`, `GitCheckout`.
- `GlobalCacheTracker`: owns the SQLite `Connection` and session-level `auto_gc_checked_this_session` optimization.
- Database lifecycle: `GlobalCacheTracker::new`, `db_path`, `migrations`.
- Read/query APIs: `registry_index_all`, `registry_crate_all`, `registry_src_all`, `git_db_all`, `git_checkout_all`.
- Auto-GC bookkeeping: `should_run_auto_gc`, `set_last_auto_gc`.
- Cleanup entry points: `clean` and `clean_inner`.
- Filesystem/db reconciliation helpers: `sync_db_with_files`, `update_parent_for_missing_from_db`, `update_db_for_removed`, `update_db_parent_for_removed_from_disk`, `populate_untracked_crate`, `populate_untracked`, `update_null_sizes`.
- Deletion planners: `get_registry_index_to_clean`, `get_registry_items_to_clean_age`, `get_registry_items_to_clean_size`, `get_registry_items_to_clean_size_both`, `get_git_co_items_to_clean`, `get_git_db_items_to_clean`, `get_git_items_to_clean_size`.
- `DeferredGlobalLastUse`: in-memory batch of timestamp updates with `mark_*_used*`, `save`, `save_no_error`, and per-table flush helpers.
- Utility/policy helpers: `is_silent_error`, `now`, `to_timestamp`, `du`, `du_git_checkout`.

## Control flow
Initialization starts in `GlobalCacheTracker::new`: Cargo asserts the package cache lock is already held, opens `.global-cache`, enables foreign keys, and applies migrations. Runtime commands mark cache usage in `DeferredGlobalLastUse`, which stores per-table timestamp maps and parent ID caches. `DeferredGlobalLastUse::save` starts a transaction, inserts or updates parent tables first (`registry_index`, `git_db`) through the `insert_or_update_parent!` macro, then flushes child tables with update-resolution guards to avoid excessive writes.

Cleanup enters through `clean`, which wraps `clean_inner` with contextual errors. `clean_inner` builds cache root paths from `GlobalContext`, starts a transaction, optionally synchronizes the database with the filesystem when download-cache cleanup is requested, and then accumulates paths to delete by applying age-based rules first and size-based rules second. Age cleanup uses SQL `DELETE ... RETURNING` queries keyed by timestamps. Size cleanup computes totals, then deletes least-recently-used rows using window functions or ordered row iteration. After path planning, `CleanContext::remove_paths` performs actual deletions; the SQL transaction is committed unless running in dry-run mode, in which case it is rolled back.

`sync_db_with_files` is the critical consistency repair path. It adds untracked parent directories, removes child rows whose files disappeared, removes parent rows whose directories disappeared while recording orphan child paths for deletion, populates missing child rows from disk, and optionally computes missing sizes when size-based GC is in play.

## Dependencies
- High-level GC options: `crate::core::gc::GcOpts`.
- Clean execution context: `crate::ops::CleanContext`.
- Locking expectations: `CacheLockMode`.
- Runtime state and filesystem helpers: `GlobalContext`, `Filesystem`, `Progress`, `ProgressStyle`, `cargo_util::paths`.
- SQLite/migrations: `rusqlite`, `crate::util::sqlite::{Migration, basic_migration}`.
- Utility types: `InternedString`, `HashMap`, `PathBuf`, `Duration`, `SystemTime`.
- Logging/verbosity: `tracing`, `cargo_util_terminal::Verbosity`.

## Integration points
- `gc.rs` delegates all actual cache cleanup and auto-GC timestamp bookkeeping to this module.
- `GlobalContext` stores both a global `GlobalCacheTracker` factory and `DeferredGlobalLastUse` queue used throughout Cargo’s download/build flows.
- Any code path that touches registry indexes, downloaded crates, extracted source directories, git DBs, or git checkouts can mark usage through `DeferredGlobalLastUse`.
- `CleanContext` abstracts actual path deletion and dry-run behavior.

## Risks
- Correctness depends on external lock discipline; the module expects Cargo-level package-cache locking rather than relying on SQLite timeouts.
- Filesystem/database synchronization can be expensive, especially when size data must be recomputed or older Cargo versions have drifted far from DB state.
- Size-based cleanup for combined download caches has an explicit `TODO` noting crate deletion should ensure corresponding source cleanup.
- The design must preserve forwards/backwards DB compatibility; migration mistakes can strand users across Cargo versions.
- Silent handling of read-only/cannot-open SQLite errors avoids user spam but can leave cache tracking stale for long periods.
- Timestamp update throttling (`UPDATE_RESOLUTION`) reduces I/O but also reduces precision for very frequent access patterns.

## Test/build signals
- No local `#[cfg(test)]` module appears in the extracted file, but the module contains extensive documentation about compatibility, performance, locking, and test environment hooks such as `__CARGO_TEST_LAST_USE_NOW`.
- The implementation uses structured tracing on most heavyweight paths, including DB sync and cleanup planning, suggesting it is performance-sensitive production infrastructure.
- `is_silent_error` explicitly distinguishes read-only/cannot-open SQLite failures for runtime UX, indicating this path is expected in real installations.
