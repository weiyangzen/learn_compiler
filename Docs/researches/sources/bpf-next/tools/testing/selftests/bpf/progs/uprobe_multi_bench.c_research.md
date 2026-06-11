# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_bench.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_bench.c`
Purpose: minimal benchmark counter for multi-uprobe overhead. Important symbols: global `count` and `uprobe_bench` attached to `uprobe_multi_func_*` in a local test binary path. Integration role: benchmark harness increments one counter per hit. Risks/study: path-specific section string is part of the test contract.
