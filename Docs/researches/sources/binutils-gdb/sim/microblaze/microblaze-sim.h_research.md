# Research: sources/binutils-gdb/sim/microblaze/microblaze-sim.h

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/microblaze/microblaze-sim.h`
- Purpose: defines the MicroBlaze CPU state blob used by the simulator runtime.
- Important symbols/configuration: `struct microblaze_regset` contains 32 GPRs, two special registers (`pc`, `msr`), execution counters, and IMM-extension state (`imm_enable`, `imm_high`); `MICROBLAZE_SIM_CPU` casts `CPU_ARCH_DATA`.
- Dependencies/integration: paired with `microblaze.h` macros and the register fetch/store functions in `interp.c`.
- Risks/study notes: struct order is debugger-facing per comment, so layout changes are ABI-sensitive; only two special registers are modeled here.
