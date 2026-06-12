# Research: sources/distcc/include_server/statistics.py

## Purpose
Provides mutable module-level counters and timers for observing include-server behavior across translation-unit analyses.

## Important APIs/Data Structures
- Global counters such as `resolve_expr_counter`, `sys_stat_counter`, `parse_file_counter`, and `translation_unit_counter`.
- Timing globals: `start_time`, `translation_unit_time`, `min_time`, `max_time`, and `total_time`.
- `StartTiming()`, `EndTiming()`, and `PrintStatistics(include_analyzer)`.

## Control Flow
`StartTiming()` increments the translation-unit count and captures `time.perf_counter()`. `EndTiming()` computes elapsed time and updates min/max/total aggregates. `PrintStatistics()` emits a report using both the globals and fields pulled from the passed `include_analyzer`.

## Dependencies
Only imports `time`, but assumes the caller passes an analyzer object exposing `translation_unit`, `master_cache`, `include_dir_pairs`, `quote_dirs`, `angle_dirs`, `quote_dirs_set`, and `angle_dirs_set`.

## Integration Points
This module is a shared state bucket for the include server. Other components increment counters during parsing, stat-cache lookups, include resolution, and closure computation, then call `PrintStatistics()` for diagnostics.

## Risks
All state is global and unsynchronized, so reuse across concurrent analyses would mix metrics. `PrintStatistics()` also relies on optional analyzer attributes and silently changes output shape when they are absent.

## Test/Build Signals
There are no inline tests here. Runtime output and nonzero counters are the main signal that higher-level include analysis exercised the instrumentation paths.
