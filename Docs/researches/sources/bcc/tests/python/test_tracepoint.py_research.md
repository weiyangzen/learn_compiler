# Research: sources/bcc/tests/python/test_tracepoint.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_tracepoint.py`
- Purpose: tests tracepoint probe generation and `TP_DATA_LOC_READ_CONST` support.
- Important symbols/configuration: `TRACEPOINT_PROBE(sched, sched_switch)` increments per-`next_pid`; second test captures `sched_process_exec.filename` into a fixed struct field.
- Dependencies: `bcc`, `sleep`, `subprocess`, kernel >= 4.7.
- Integration role: validates both simple tracepoint args access and data-loc string extraction macros.
- Risks: depends on live scheduler/exec activity and kernel tracepoint field layouts.
- Study notes: the second test is a practical template for copying tracepoint variable-length strings into map values.
