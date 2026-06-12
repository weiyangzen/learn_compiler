# Research: sources/ccache/src/ccache/core/statistics.cpp
## Purpose
Formats aggregated cache statistics into human-readable and machine-readable reports and maintains the mapping from internal `Statistic` values to external IDs and descriptions.

## Important APIs/Data Structures
- `Statistics::get_statistics_ids`, `format_human_readable`, `format_machine_readable`, `get_id_map`, and `get_zeroable_fields`.
- Internal `StatisticsField` table binds each `Statistic` to an ID string, human description, and behavior flags (`FLAG_NOZERO`, `FLAG_NEVER`, `FLAG_ERROR`, `FLAG_UNCACHEABLE`).
- Helper functions `format_timestamp`, `percent`, `count_stats`, `get_stats`, `prepare_statistics_entries`, and `add_ratio_row`.

## Control Flow
- Construction snapshots a `StatisticsCounters` value object.
- Human-readable formatting computes totals, groups counters into cacheable/uncacheable/error/local/remote sections, and conditionally expands detail based on verbosity and whether the source is the stats log.
- Machine-readable formatting collects sortable `(id, value)` pairs, appends config-derived synthetic fields, and emits either tab-separated lines or JSON.

## Dependencies
- Depends on `Config`, `StatisticsCounters`, time helpers, path/formatting utilities, and `util::TextTable`.

## Integration Points
- CLI commands `--show-stats`, `--print-stats`, `--show-log-stats`, and `--print-log-stats` all route through this class.
- `StatsLog` relies on `get_id_map()` to translate logged IDs back into counters.

## Risks
- `k_statistics_fields` is the single source of truth for printed IDs and descriptions; a mismatch with `Statistic` ordering would break reporting and stats-log parsing.
- Human-readable output includes derived ratios and config-dependent size units, so changes can alter scripts or golden tests if they parse text output instead of using machine-readable mode.
- JSON output is hand-built and assumes there is at least one field to remove a trailing comma from.

## Test/Build Signals
- There is a static assertion tying the field-table size to `Statistic::END`, which guards enum/table drift at compile time.
- Verbosity branches and `from_log` behavior imply multiple output snapshots need coverage, especially for remote-storage counters and zero/empty cases.
