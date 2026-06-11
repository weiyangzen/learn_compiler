# Research: sources/bpf-next/tools/perf/scripts/python/event_analyzing_sample.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/event_analyzing_sample.py`
- Purpose: generic perf-sample analysis script that stores events into SQLite and prints grouped summaries, with special handling for PEBS load-latency samples.
- Important symbols: module-global SQLite connection on `/dev/shm/perf.db`, `trace_begin`, `process_event`, `insert_db`, `show_general_events`, `show_pebs_ll`, `trace_end`.
- Dependencies: `sqlite3`, `math`, `EventClass` helpers, `perf_trace_context`; expects raw sample buffers and symbol/dso metadata in `param_dict`.
- Integration role: demonstrates using Python perf script callbacks as an ETL stage into a queryable database.
- Risks: hard-coded DB path to `/dev/shm/perf.db`; autocommit/no batching may still be expensive at scale; event classification inherits the raw-buffer-length fragility from `EventClass.py`; no schema cleanup between runs.
- Study notes: the two reporting functions show the intended downstream analysis style after ingestion, not just raw event capture.
