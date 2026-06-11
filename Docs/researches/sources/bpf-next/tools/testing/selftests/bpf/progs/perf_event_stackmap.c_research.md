# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/perf_event_stackmap.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/perf_event_stackmap.c`
Purpose: basic perf-event stack capture coverage. It defines `stackmap`, `stackdata_map`, status globals, and `oncpu()` which tests both `bpf_get_stackid()` and `bpf_get_stack()` for kernel and user stacks. Integration role is minimal functional coverage of stack helpers and stack-trace map plumbing.
