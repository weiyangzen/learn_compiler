# Research: sources/bpf-next/arch/sh/kernel/cpu/fpu.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/fpu.c`
Generic task-level FPU state lifecycle: lazy allocation/initialization in `init_fpu()`, and trap-driven restore in `fpu_state_restore()`. It depends on `task_xstate_cachep`, `boot_cpu_data.flags`, trap helpers, and current-thread metadata; the critical risk is enabling IRQs during first-use allocation and killing the task on allocation failure.
