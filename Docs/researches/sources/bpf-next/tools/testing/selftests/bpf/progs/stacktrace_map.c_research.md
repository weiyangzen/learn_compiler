# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_map.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_map.c`
Purpose: capture stack ids and raw stack data on `sched_switch`. `oncpu()` optionally skips via `control_map`, stores the returned stack id into `stackid_hmap`, and copies stack bytes into `stack_amap` via `bpf_get_stack()`. Study note: it cross-checks stack-trace map and array map behavior using the same key.
