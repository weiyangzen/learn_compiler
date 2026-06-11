# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uretprobe_stack.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uretprobe_stack.c`
Purpose: captures user stacks at uprobe/uretprobe/USDT entry and return, including recursion cases. Important symbols: multiple stack buffers and length globals, `BPF_UPROBE`/`BPF_URETPROBE`/`BPF_USDT` programs on targets `1` through `4`, and static `recur` flags for `target_1`. Dependencies/integration: uses `bpf_get_stack(..., BPF_F_USER_STACK)`. Risks/study: recursive entry/return ordering is explicitly tested; no map state, only globals.
