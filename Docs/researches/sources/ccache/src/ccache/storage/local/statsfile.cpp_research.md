# Research: sources/ccache/src/ccache/storage/local/statsfile.cpp

## Purpose
Implements persistent read/update access to per-directory statistics files used by the local cache.

## Important APIs/data structures
The file implements `storage::local::StatsFile::StatsFile`, `read()`, and `update()`. It works with `core::StatisticsCounters`, `util::LockFile`, and `core::AtomicFile`.

## Control flow
`read()` loads the text file into memory, parses one unsigned integer per line with `strtoull`, and maps each parsed value into the indexed counter array. Missing files are treated as zero-filled counters. `update()` acquires a lock on the stats path, reads the current counters, runs a caller-supplied mutation callback, and rewrites the file atomically unless `OnlyIfChanged::yes` suppresses identical writes.

## Dependencies
Depends on local filesystem/file helpers, atomic text-file replacement, and the shared `StatisticsCounters` layout. Logging is used to soften write failures.

## Integration points
`LocalStorage` uses this class for deferred statistic flushing, cleanup evaluation, recounts, recompression size fixes, and global stats aggregation. The stats-file textual format here is the persistence contract for the cache accounting layer.

## Risks
The parser is positional rather than schema-aware, so counter ordering changes would break backward compatibility. Write failures are intentionally non-fatal, which protects shutdown paths but can hide accounting drift.

## Test/build signals
The implementation is small and deterministic, so it is likely covered indirectly by stats and cleanup tests. Explicit locking and atomic rewrite behavior suggest concurrency and crash-safety were design constraints.
