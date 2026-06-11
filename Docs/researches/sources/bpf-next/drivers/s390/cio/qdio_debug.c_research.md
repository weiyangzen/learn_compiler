# Research: sources/bpf-next/drivers/s390/cio/qdio_debug.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/qdio_debug.c`
- Purpose: QDIO debugfs and s390 debug-buffer support, including per-device DBF allocation and queue/statistics views.
- Important symbols: `qdio_allocate_dbf`, `qdio_setup_debug_entries`, `qdio_shutdown_debug_entries`, `qdio_debug_init/exit`, `qstat_show`, `qperf_show`.
- Dependencies: debugfs, seq_file, s390 debug buffers, QDIO queue/state helpers, and `qdio_get_ssqd_desc`.
- Integration role: observability layer for QDIO queues, buffer states, perf counters, and SSQD dumps.
- Risks: debugfs write handler directly toggles and clears live perf stats; readers depend on current queue pointers remaining valid. DBF reuse is keyed by generated name, not object identity.
- Study notes: the `statistics` file is read/write and doubles as a simple perf-stat enable switch.
