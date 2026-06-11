# Research: sources/bpf-next/arch/csky/kernel/traps.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/traps.c`
Sets up the vector table and handles exception dispatch, fatal oopses, trap-to-signal translation, and interaction with kprobes/uprobes/FPU emulation. `pre_trap_init` and `trap_init` bind vectors to assembly entrypoints; `die`, `do_trap_error`, and `trap_c` implement the runtime path. This is a core architectural file; risk is high because page faults, breakpoints, single-step, FPU helpers, and SMP reset vector setup all live here.
