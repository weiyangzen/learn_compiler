# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf600.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf600.c`
Purpose: deep-stack `pyperf` build with `STACK_MAX_LEN 600` and capped `UNROLL_COUNT 150`. Risk/study note: comments make clear this is about keeping BPF jump offsets and total instruction count within architecture/compiler limits.
