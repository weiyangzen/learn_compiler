# Research: sources/bpf-next/tools/perf/scripts/python/task-analyzer.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/task-analyzer.py`
- Purpose: detailed `sched_switch` trace analyzer that prints per-run task timelines and optional summaries, CSV exports, filtering, highlighting, renaming, and inter-arrival statistics.
- Important symbols/config: global `args`, `_COLORS`, `db`, `Task`, `Timespans`, and `Summary`; `trace_begin()` parses CLI state and initializes headers, while `sched__sched_switch()` is the only event consumer.
- Dependencies/integration: depends on perf `sched:sched_switch` samples with raw `perf_sample_dict["sample"]["time"]`; output can go to stdout or CSV files and uses `decimal.Decimal` to avoid timestamp rounding drift.
- Risks/study notes: `_record_cleanup()` rebinds a local slice and does not actually trim caller lists, so non-summary mode still accumulates history; `quit()` is used as a control-flow exit when passing the time limit; extensive formatting logic makes this file a good study target for perf script UX, but not for simplicity.
