# Research: sources/bpf-next/arch/arc/kernel/fpu.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/fpu.c`
This file handles task-switch FPU state, with separate implementations for ARCompact and non-ARCompact/ARCv2. ARCompact uses `dexcl*`/`daddh*` instruction tricks to exchange double-precision FP regs without serializing `SR`; ARCv2-style code saves/restores FPU control and status aux regs and initializes FPU state in `fpu_init_task()`. Integration role is architecture-specific thread FPU context management. Risk: these routines assume exact hardware register semantics and config gating (`CONFIG_ARC_FPU_SAVE_RESTORE`); mistakes corrupt floating-point state across tasks.
