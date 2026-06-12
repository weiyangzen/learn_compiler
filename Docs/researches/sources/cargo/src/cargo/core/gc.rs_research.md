# Research: sources/cargo/src/cargo/core/gc.rs

## Purpose
This file provides Cargo’s high-level garbage-collection interface for global cache cleanup. It defines automatic GC entry points, user-configurable GC options, and the locking/configuration layer that delegates actual cache database work to `global_cache_tracker`.

## Important APIs/data structures
- `auto_gc(gctx)`: opportunistic automatic GC entry point used during normal commands.
- `GcOpts`: CLI/config-driven retention settings for age- and size-based cleanup across source, crate, index, and git caches.
- `GcOpts` helpers: `is_download_cache_opt_set`, `is_download_cache_size_set`, `set_max_download_age`, `update_for_auto_gc`, `update_for_auto_gc_config`.
- `Gc<'a, 'gctx>`: coordinator that owns a package-cache mutate lock and a mutable `GlobalCacheTracker`.
- `Gc::new`, `Gc::auto`, `Gc::gc`: lifecycle methods for acquiring the lock, deciding whether auto-GC should run, and invoking cleanup.
- Parsing helpers: `parse_frequency`, `parse_time_span`, `parse_human_size`, plus config-specific wrappers.
- `GlobalCleanConfig`: deserialized `cache.global-clean` config table.

## Control flow
`auto_gc` first disables automatic cleanup when networking is not allowed, preferring not to delete caches while offline. It then calls `auto_gc_inner`, which tries to acquire an exclusive mutate lock opportunistically; if another process already holds a lock, auto-GC silently skips. After asserting deferred last-use updates are empty, it constructs a `GlobalCacheTracker`, wraps it in `Gc`, creates a `CleanContext`, and calls `Gc::auto`.

`Gc::auto` loads `cache.auto-clean-frequency`, parses it into a duration or disabled state, asks `GlobalCacheTracker::should_run_auto_gc` whether this session should clean, loads `cache.global-clean`, derives a `GcOpts`, and then runs `gc`. On success it records `last_auto_gc` unless the run was a dry-run. `Gc::gc` is intentionally thin and currently delegates all real deletion logic to `GlobalCacheTracker::clean`, leaving room for future non-global-cache cleanup.

The parsing helpers normalize user-facing config and CLI text into `Duration` and byte counts with targeted error messages. `maybe_newer_span` ensures overlapping constraints choose the shorter retention span.

## Dependencies
- Cache tracking backend: `crate::core::global_cache_tracker::{self, GlobalCacheTracker}`.
- Clean execution context: `crate::ops::CleanContext`.
- Locking: `CacheLock`, `CacheLockMode`.
- Global runtime state: `GlobalContext`.
- Error formatting: `anyhow`, `CargoResult`.
- Config deserialization: `serde::Deserialize`.

## Integration points
- Called from higher-level Cargo commands that want automatic cache cleanup after meaningful work.
- Manual `cargo clean` flows can construct `Gc` and call `Gc::gc` with explicit `GcOpts`.
- Relies on `GlobalContext` for config lookup, lock acquisition, network policy, shell verbosity, and deferred last-use state.
- Delegates all database/file synchronization and deletion policy to `GlobalCacheTracker`.

## Risks
- Automatic GC is disabled offline by design, so prolonged offline use can accumulate stale cache data indefinitely.
- Cleanup depends on successful deferred last-use flushing elsewhere; stale timestamps can distort age-based eviction.
- Time-span parsing uses an average month length, which is acceptable for retention but not exact calendar semantics.
- `parse_human_size` truncates floating-point byte calculations via cast, which can round down.
- Because `Gc::gc` currently only delegates to global-cache cleanup, callers might assume target-directory cleanup exists here when it does not.

## Test/build signals
- This file contains a local `#[cfg(test)] mod tests` covering time-span parsing, frequency parsing, error text, and human-size parsing.
- `auto_gc` reports errors differently depending on `global_cache_tracker::is_silent_error` and shell verbosity, indicating real runtime handling paths are expected and intentionally observable.
- The inline docs explicitly mark this module as the high-level GC interface and reference `cargo clean`, which is a strong integration signal.
