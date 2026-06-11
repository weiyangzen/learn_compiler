# Research: sources/bpf-next/arch/x86/include/asm/fpu/sched.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fpu/sched.h`
Defines scheduling-time FPU save behavior via `switch_fpu()` and declares clone/drop/flush helpers. It ties task flags, CPU feature checks, lazy restore (`TIF_NEED_FPU_LOAD`), and tracing together; the critical detail is that only non-kthread, non-user-worker tasks with active FPU state are saved lazily, with `last_cpu` preserved for same-CPU fast restore.
