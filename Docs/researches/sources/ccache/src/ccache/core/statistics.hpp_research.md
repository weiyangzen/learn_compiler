# Research: sources/ccache/src/ccache/core/statistics.hpp
## Purpose
Declares the statistics-reporting façade that turns raw counters into external IDs and formatted reports.

## Important APIs/Data Structures
- Constructor `explicit Statistics(const StatisticsCounters& counters)`.
- Reporting methods `get_statistics_ids`, `format_human_readable`, `format_machine_readable`, and `counters()`.
- Static helpers `get_id_map` and `get_zeroable_fields`.

## Control Flow
- The interface suggests immutable reporting: callers construct an instance from counters, then render one or more views without mutating shared state.

## Dependencies
- Depends on `Statistic`, `StatisticsCounters`, `util::TimePoint`, and `Config`.

## Integration Points
- Used by CLI stats commands and `StatsLog`.
- `get_zeroable_fields` likely informs local-storage zeroing behavior.

## Risks
- `m_counters` is stored by value, so large counter snapshots are copied; that is simple and safe but relevant if the structure grows substantially.

## Test/Build Signals
- Inline `counters()` exposes the snapshot for verification in tests without giving mutating access.
