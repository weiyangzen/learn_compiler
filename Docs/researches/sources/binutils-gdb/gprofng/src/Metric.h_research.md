# Research: sources/binutils-gdb/gprofng/src/Metric.h

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/Metric.h`
Declares `Metric` as a `BaseMetric` derivative with additional subtype, visibility, and display-string state. The nested `HistMetric` struct carries per-column rendering metadata (`width`, max widths, three legend lines, compare-mode indices), and inline helpers define visibility semantics such as `is_visible()`, `is_tvisible()`, and `is_time_val()`.

This header is the public contract used by metric-list construction and annotation rendering. Study note: `get_name()`/`get_abbr()` return internal pointers, not duplicates, so callers must treat them as borrowed.
