# Research: sources/bpf-next/arch/parisc/include/asm/processor.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/processor.h`
Broad CPU/task ABI header: task-size/map-base policy, system/per-CPU info structs, `thread_struct`, userspace startup via `start_thread`, coherency detection, trap/interrupt prototypes, and CPU/driver init hooks. It integrates with exec, scheduling, SMP, traps, and platform init; the most important study point is `start_thread`, which codifies PA’s upward-growing stack ABI and register initialization rules.
