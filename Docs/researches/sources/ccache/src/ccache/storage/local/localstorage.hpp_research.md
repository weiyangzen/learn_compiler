# Research: sources/ccache/src/ccache/storage/local/localstorage.hpp

## Purpose
Declares the public and private interface for the local storage backend, including cache entry operations, statistics access, cleanup, recompression, and lock-path helpers.

## Important APIs/data structures
Key declarations are `CompressionStatistics`, `FileType`, `LocalStorage`, `AddedRawFile`, `LookUpCacheFileResult`, and `EvaluateCleanupResult`. Public APIs include `get`, `put`, `remove`, `put_raw_files`, `clone_hard_link_or_copy_file`, `zero_all_statistics`, `get_all_statistics`, `evict`, `clean_all`, `wipe_all`, `get_compression_statistics`, and `recompress`.

## Control flow
The header shows that write operations funnel through `put` and `put_raw_files`, then later through `finalize()` for deferred stats flushing. Cleanup work is layered: public methods route to `do_clean_all`, `perform_automatic_cleanup`, and `evaluate_cleanup`, while low-level helpers manage per-directory stats and locks. The inline `get_statistics_updates()` exposes deferred counter state to callers without forcing disk I/O.

## Dependencies
It depends on ccache core result/statistics types, `Hash::Digest`, the local `StatsFile` and utility helpers, `storage::Overwrite`, and locking/time abstractions from `util`.

## Integration points
`storage::Storage` embeds `LocalStorage` directly as `local`. External code also relies on this header for raw-file path derivation and statistics maintenance. The declared private helpers encode the cache directory layout that other local-storage code must not contradict.

## Risks
Because the header exposes many responsibilities through one class, interface changes have broad ripple effects. The class stores deferred state such as `m_counter_updates`, `m_added_raw_files`, and `m_stored_data`, so lifecycle misuse around `finalize()` can create silent accounting bugs.

## Test/build signals
The header is part of the main storage subsystem and includes only stable interfaces, suggesting most validation happens through integration tests and command-level cache exercises. The amount of private cleanup/accounting machinery signals that behavior correctness matters more than narrow unit isolation.
