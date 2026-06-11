# Research: sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/EventClass.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/EventClass.py`
- Purpose: classifies raw perf sample buffers into generic vs Intel PEBS-derived event objects and extracts structured fields.
- Important symbols: event type constants, `create_event`, base `PerfEvent`, `PebsEvent`, `PebsNHM`.
- Dependencies: `struct`; implicit knowledge of raw PEBS record sizes and layouts.
- Integration role: helper for analysis scripts such as `event_analyzing_sample.py`.
- Risks: event typing is based solely on raw buffer length; buffer layout assumptions are architecture/model specific and undocumented beyond comments; no validation for short/malformed buffers.
- Study notes: useful if studying perf raw sample payload handling, especially old Intel PEBS formats.
