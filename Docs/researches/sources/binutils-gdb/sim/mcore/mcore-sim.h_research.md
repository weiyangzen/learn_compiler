# Research: sources/binutils-gdb/sim/mcore/mcore-sim.h

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mcore/mcore-sim.h`
- Purpose: defines the MCore architectural register layout and per-CPU state block stored in `CPU_ARCH_DATA`.
- Important symbols/configuration: `struct mcore_regset` fixes the GDB-visible register ordering (`gregs`, `alt_gregs`, `cregs`, `pc`); `NUM_MCORE_REGS` flattens this layout for register fetch/store; `struct mcore_sim_cpu` adds `active_gregs` plus cycle/instruction counters.
- Dependencies/integration: used by interpreter macros and by register accessor hooks installed during `sim_open`.
- Risks/study notes: comment says only control regs `0..12` are implemented, but the flattened array includes all 32; any change in struct ordering is ABI-sensitive relative to GDB register numbering.
