# Research: sources/bpf-next/tools/perf/scripts/python/sched-migration.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/sched-migration.py`
- Purpose: GUI-oriented toy visualizer for runqueue load and task migration over time, building timeslices from scheduler events and rendering via `SchedGui`.
- Important symbols/config: `RunqueueSnapshot`, `TimeSlice`, `TimeSliceList`, and `SchedEventProxy` model per-CPU task sets, migration/wakeup events, and total load; `threads` caches PID-to-name mappings.
- Dependencies/integration: depends on perf scheduler callbacks plus GUI classes from `SchedGui` and `wx` at `trace_end()`; uses `EventHeaders` from `Core`.
- Risks/study notes: code is Python-2-biased; `find_time_slice()` uses `/` for midpoint calculation, which yields floats on Python 3 and breaks indexing; `RunqueueSnapshot.__repr__()` calls `origin_tostring()` which is not defined in this file.
