# Research: sources/bpf-next/tools/perf/python/counting.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/python/counting.py`
- Purpose: minimal example of using the Python `perf` bindings to open events, enable them, busy-loop, then read counts.
- Important symbols: `main(event)`, `perf.parse_events`, per-`evsel` `read_format` flags, `evsel.read(cpu, thread)`.
- Dependencies: external `perf` Python module and its event-list abstractions.
- Integration role: sample/client code demonstrating basic counting mode rather than library infrastructure.
- Risks: busy loop is synthetic and timing-insensitive; no error handling around event open/read; default events assume standard software counters exist.
- Study notes: useful for seeing the expected binding surface for `perf.evlist`/`perf.evsel`.
