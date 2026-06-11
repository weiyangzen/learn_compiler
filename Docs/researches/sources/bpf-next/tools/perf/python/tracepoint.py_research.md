# Research: sources/bpf-next/tools/perf/python/tracepoint.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/python/tracepoint.py`
- Purpose: example tracepoint consumer for `sched:sched_switch` using the Python perf bindings.
- Important symbols: `change_proctitle`, `main`, `perf.cpu_map`, `perf.thread_map`, `perf.parse_events`, `evlist.read_on_cpu`.
- Dependencies: `perf` module and optional `setproctitle`.
- Integration role: sample script for record-style event polling rather than counter reads.
- Risks: infinite loop with no shutdown path; broad exception around `setproctitle`; assumes returned sample objects expose specific `sched_switch` fields.
- Study notes: demonstrates how perf script-like sample objects are surfaced in Python.
