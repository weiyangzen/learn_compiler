# Research: sources/bpf-next/tools/perf/python/twatch.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/python/twatch.py`
- Purpose: experimental watcher for thread lifetime/context-switch records using a dummy software event.
- Important symbols: manual `perf.evsel(...)` construction, `perf.evlist`, `mmap`, `poll`, `read_on_cpu`.
- Dependencies: `perf` Python bindings and PERF record metadata constants.
- Integration role: another example client, focused on record-stream monitoring with custom sample settings.
- Risks: legacy tab-indented style, no CLI, infinite loop, and no validation of event types before printing generic event objects.
- Study notes: comment explains why `COUNT_SW_DUMMY` and `freq=0` are used to avoid timer/nohz side effects.
