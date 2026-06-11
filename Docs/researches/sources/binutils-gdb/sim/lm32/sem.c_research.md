# Research: sources/binutils-gdb/sim/lm32/sem.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/lm32/sem.c`
Function-per-instruction version of LM32 semantics, again machine-generated from CGEN, with `FAST_P` selecting alternate symbol names and suppressing `CGEN_TRACE_RESULT`. Each `SEM_FN_NAME(lm32bf,...)` implements one instruction’s register/memory/branch behavior and returns next `SEM_PC`; the bottom `sem_fns[]` table and `init_idesc_table` install either `sem_fast` or `sem_full` handlers after validating machine compatibility via `CGEN_INSN_MACH_HAS_P`. Dependencies are `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`, and trap/user helpers declared elsewhere. Study note: this is the clearest file for exact LM32 ISA behavior, while `sem-switch.c` is the same logic optimized for dispatch style.
