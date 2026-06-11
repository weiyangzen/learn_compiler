# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_sleepable.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_sleepable.c`
Compares normal vs sleepable uprobe tail-call behavior. `uprobe_normal` and `uprobe_sleepable_1` both tail-call into `jmp_table`, while `uprobe_sleepable_2` increments `executed` only for `my_pid`; this file is about compatibility of tail-call dispatch across sleepable and non-sleepable tracing programs.
