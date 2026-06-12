# Research: sources/ccache/src/ccache/core/statslog.cpp
## Purpose
Implements append-only stats-log reading and writing, allowing ccache to record result IDs per input and later aggregate them back into counter totals.

## Important APIs/Data Structures
- `StatsLog::read()` replays a text log into `StatisticsCounters`.
- `StatsLog::log_result(const fs::path&, const std::vector<std::string>&)` appends a comment line naming the input file, followed by one result ID per line.

## Control Flow
- Reading loads the statistics ID map from `Statistics::get_id_map()`, skips comment lines beginning with `#`, and increments counters for recognized IDs.
- Writing opens the file in append-binary mode, acquires a best-effort file lock, emits the input-file marker, then writes result IDs and flushes before releasing the lock.

## Dependencies
- Depends on `Statistics`, `StatisticsCounters`, file locking, file streams, filesystem/path helpers, and logging.

## Integration Points
- CLI log-stat commands operate entirely through this file.
- Producers likely log result IDs generated from `Statistics::get_statistics_ids()`, making this file the reverse half of that encoding.

## Risks
- `read()` accesses `line[0]` without first checking for empty lines, so blank lines in the log would be unsafe unless upstream log writers avoid them.
- Lock acquisition failures are ignored deliberately, favoring availability over perfect serialization; concurrent writers can still interleave in pathological environments.

## Test/Build Signals
- The append-only text format is simple enough for fixture-based tests.
- Unknown IDs are logged but ignored, signaling a forward-compatibility stance for mixed-version logs.
