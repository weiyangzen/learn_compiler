# Research: sources/binutils-gdb/sim/lm32/sim-main.h

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/lm32/sim-main.h`
Primary LM32 simulator header that ties libsim, CGEN, LM32 opcode descriptions, and LM32-specific helpers together. It defines `WITH_SCACHE_PBB 1`, the per-CPU arch payload `struct lm32_sim_cpu` containing `LM32BF_CPU_DATA` when CPU macros are enabled, overrides `SIM_CORE_SIGNAL` to route faults to `lm32_core_signal`, and declares trap/user helper entry points consumed by generated semantics. Integration role is ABI-level: any LM32 C file including it gets the right CPU layout, core-fault behavior, and helper prototypes. Study note: the `WANT_CPU_*` gating means struct layout depends on compile context, which is a common libsim/CGEN sharp edge.
