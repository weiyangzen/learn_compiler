# Research: sources/bpf-next/tools/perf/python/ilist.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/python/ilist.py`
- Purpose: interactive TUI for browsing PMUs/events/metrics and live-reading selected counters.
- Important symbols: abstract `TreeValue`, concrete `Metric` and `PmuEvent`, modal screens (`ErrorScreen`, `SearchScreen`), `Counter`/`CounterSparkline`, and `IListApp`.
- Dependencies: `perf` Python bindings plus `textual` UI framework; metric descriptions come from `perf.metrics()` and PMU descriptions from `perf.pmus()`.
- Integration role: developer-facing exploration tool sitting on top of perf’s runtime event/metric discovery APIs.
- Risks: many bare `except:` blocks hide parse/open/read problems; `query(...).first(...)` assumptions may race with rendering; search is substring-only and case-normalized manually; frequent disable/read/enable cycles may be expensive.
- Study notes: the tree-building logic shows the runtime shape of perf’s metric metadata, especially `MetricGroup` nesting via `<metric>_group`.
