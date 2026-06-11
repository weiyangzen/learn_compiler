# Research: sources/bpf-next/arch/openrisc/include/asm/fpu.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/fpu.h`
Purpose: minimal FPU save/restore abstraction. Under `CONFIG_FPU`, `save_fpu()`/`restore_fpu()` move `SPR_FPCSR` into `task->thread.fpcsr`; otherwise they are no-ops. Integration role: scheduler/task-switch support for the FPU status register only.
