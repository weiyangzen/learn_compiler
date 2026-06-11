# Research: sources/binutils-gdb/sim/lm32/cpu.c

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/cpu.c`
Purpose: machine-generated accessor wrappers for LM32 architectural state.

Important symbols/configuration: getters/setters for `h_pc`, `h_gr[32]`, and `h_csr[32]`: `lm32bf_h_pc_get/set`, `lm32bf_h_gr_get/set`, `lm32bf_h_csr_get/set`.

Dependencies: `sim-main.h` and `cgen-ops.h`; actual storage comes from `LM32BF_CPU_DATA` macros in `cpu.h`.

Integration role: these wrappers are used by register access, device models, and other handwritten code that should not reach directly into macros.

Risks: no bounds checking on register indices; callers must supply valid CSR/GPR numbers.

Study notes: this is intentionally thin glue around the generated `CPU(...)` access macros.
