# Research: sources/binutils-gdb/include/sim/sim-frv.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-frv.h`
- Purpose: FR-V simulator/GDB register numbering.
- Important symbols: ranges for GRs, FRs, PC, and a base number for up to 4096 SPRs (`SIM_FRV_SPR0_REGNUM`).
- Integration role: debugger can compute SPR register numbers by adding architecture-specific offsets like `H_SPR_*`.
- Risks/study notes: this header intentionally delegates actual SPR offset names to another header (`opcodes/frv-desc.h`), so it is only half of the mapping story.
