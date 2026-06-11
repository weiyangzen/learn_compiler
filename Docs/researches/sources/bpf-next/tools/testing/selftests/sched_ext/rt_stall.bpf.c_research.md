# Research: sources/bpf-next/tools/testing/selftests/sched_ext/rt_stall.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/rt_stall.bpf.c`
Purpose: minimal sched_ext scheduler used only to check whether RT tasks can starve SCX tasks. Key symbols: UEI exit recording and named `rt_stall_ops`. Integration: all substantive workload logic is in userspace; BPF side only needs a valid scheduler attachment. Study note: this is intentionally skeletal because the kernel’s ext deadline server behavior is what matters.
