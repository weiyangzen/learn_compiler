# Research: sources/bpf-next/tools/perf/tests/task-exit.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/task-exit.c`
Internal mmap-ring test for correct counting of `PERF_RECORD_EXIT` from a trivial workload. It prepares a dummy evlist/workload, enables task events on the first evsel, starts the workload, repeatedly polls and drains the mmap until the child exits, and expects exactly one exit record. Dependencies are workload preparation, evlist mmap/poll, signal handlers, and thread/cpu map setup. Integration role is regression coverage for task-exit event emission and delivery. Risk: polling/retry logic is timing-based but bounded to 1000 iterations.
