# Research: sources/bpf-next/tools/perf/tests/thread-map.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/thread-map.c`
Unit tests for thread-map creation, synthesis, and removal. `test__thread_map` checks current-pid and dummy maps including comm names and refcounts; `process_event` plus `test__thread_map_synthesize` validate synthetic `PERF_RECORD_THREAD_MAP` generation; `test__thread_map_remove` exercises removal from a parsed string map. Dependencies are `thread_map`, synthetic-event helpers, `prctl(PR_SET_NAME)`, and internal perf thread-map APIs. Integration role is low-level correctness coverage for thread map metadata. Risk is low and logic is deterministic.
