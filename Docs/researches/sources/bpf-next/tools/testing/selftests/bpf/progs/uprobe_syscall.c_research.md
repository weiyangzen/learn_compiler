# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_syscall.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_syscall.c`
Purpose: captures raw `pt_regs` passed to a plain uprobe. Important symbols: global `regs` and `probe()` copying `ctx` into it. Dependencies/integration: no tracing helpers beyond the implicit uprobe context. Risks/study: useful as ABI sanity check for syscall/uprobes context layout.
