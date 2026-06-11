# Research: sources/binutils-gdb/sim/or1k/traps.c

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/or1k/traps.c`
Core OR1K exception/syscall/trap/FPU-error support used by generated semantics. Important symbols are `sim_engine_invalid_insn`, `or1k32bf_fpu_error`, `or1k32bf_exception`, `or1k32bf_rfe`, `or1k32bf_mfspr`, and `or1k32bf_mtspr`; the file sets architectural state like `EEAR0`, `EPCR0`, `ESR0`, `SR[DSX/FO]`, and redirects control with `sim_engine_restart` or halts with `SIM_SIGTRAP`. Dependencies include `sim-fpu.h` status flags, CGEN-generated register macros, and simulator CPU-private state (`struct or1k_sim_cpu`) for delay-slot tracking. High-risk areas are the exception PC calculations around delay slots, the warning-only behavior for illegal user-mode SPR access, and the fast-mode FPU caveat where missing tracing/profiling can prevent attribution of the faulting instruction.
