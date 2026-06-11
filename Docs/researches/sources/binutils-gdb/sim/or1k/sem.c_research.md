# Research: sources/binutils-gdb/sim/or1k/sem.c

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/or1k/sem.c`
Machine-generated per-instruction semantic function table for OR1K; it is the function-pointer counterpart to `sem-switch.c`. Each `SEM_FN_NAME(or1k32bf,...)` function implements one decoded instruction and is registered in `sem_fns[]`, then installed into `CPU_IDESC(current_cpu)` by `init_idesc_table`, selecting `sem_fast` or `sem_full` based on `FAST_P` and machine compatibility. Dependencies are the CGEN runtime (`cgen-mem.h`, `cgen-ops.h`), simulator register/memory macros, and helper routines in the OR1K runtime; visible semantics match the same instruction families as `sem-switch.c`, including FPU rounding-mode use from `FPCSR`. The main study point is integration: decoders fill `IDESC`, this file binds semantic functions to those descriptors, and `x_invalid` is the fallback for unsupported instructions on a given machine.
