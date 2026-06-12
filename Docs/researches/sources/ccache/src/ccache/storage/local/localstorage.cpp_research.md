# Research: sources/ccache/src/ccache/storage/local/localstorage.cpp

## Purpose
Implements the concrete local cache backend for ccache. The file owns cache-file lookup, writes, reads, raw sidecar file handling, statistics updates, automatic cleanup, full-cache cleanup, recompression, and temporary-directory maintenance.

## Important APIs/data structures
`storage::local::LocalStorage` is the central type. Important helpers are `Level1Counters`, `Level2Counters`, `CleanDirResult`, `LookUpCacheFileResult`, `CompressionStatistics`, and `StatsFile`. It depends heavily on `core::AtomicFile`, `core::CacheEntry::Header`, `core::FileRecompressor`, `core::StatisticsCounters`, `util::DirEntry`, `util::LockFile`, and `util::LongLivedLockFileManager`.

## Control flow
`finalize()` flushes accumulated statistics into one selected L2 stats file, repairs old raw-file accounting, optionally triggers automatic cleanup, and cleans the internal temp dir when the default temp directory is used. `get()` resolves the on-disk path with `look_up_cache_file`, reads bytes, refreshes mtime for LRU behavior, and records hit/miss counters. `put()` writes through `AtomicFile`, acquires the level-2 content lock before commit, updates size/file counters, and may move the entry to a deeper or shallower cache level. `put_raw_files()` stores raw sidecar files and tracks them for possible later relocation. Cleanup flows split between `perform_automatic_cleanup()`, `do_clean_all()`, `wipe_all()`, and `evaluate_cleanup()`, all of which use stats files plus content locks to decide which directories to trim or recount. Recompression uses a thread pool to scan 256 cache subdirectories and updates aggregate size counters after each recompressed file.

## Dependencies
This implementation depends on config-derived paths and policies from `Config`, filesystem helpers from `util`, cache-entry parsing and recompression from `core`, statistics serialization via `StatsFile`, and traversal helpers from `storage/local/util.cpp`. It also relies on lock-file abstractions to serialize destructive directory operations.

## Integration points
`storage::Storage` delegates all local cache operations to this class. Stats files produced here are later read by user-facing statistics commands. Raw-file path rules here must stay compatible with `core::result::Serializer`. Cleanup and recompression assume the `storage::local::util` directory traversal contract and the `Statistic` counter layout used throughout ccache.

## Risks
The file carries most cache consistency logic, so counter drift, lock acquisition failures, or rename races can leave stats temporarily inconsistent. Automatic cleanup intentionally trades precision for low contention, so edge cases can defer cleanup until later invocations. Old-format migration and raw-file relocation mean path layout changes have backward-compatibility risk.

## Test/build signals
The implementation is compiled into the main framework and is large enough that regressions are likely caught indirectly by cache-behavior and statistics tests rather than by a dedicated unit in this subset. Presence of migration logic, comments about historical counter bugs, and heavy logging indicate this code is expected to survive mixed-version caches and production race conditions.
