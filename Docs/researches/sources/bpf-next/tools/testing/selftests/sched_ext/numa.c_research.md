# Research: sources/bpf-next/tools/testing/selftests/sched_ext/numa.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/numa.c`
Purpose: userspace harness for NUMA-aware scheduling test. Key configuration: sets rodata flag `SCX_PICK_IDLE_IN_NODE`, mutates `numa_ops->flags = SCX_OPS_BUILTIN_IDLE_PER_NODE`, attaches, sleeps, expects `SCX_EXIT_NONE`. Study note: the userspace-side flag mutation is essential because BPF logic assumes per-node idle accounting is enabled.
