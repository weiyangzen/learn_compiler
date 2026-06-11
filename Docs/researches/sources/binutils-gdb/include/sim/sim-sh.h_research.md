# Research: sources/binutils-gdb/include/sim/sim-sh.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-sh.h`
- Purpose: SH/SH64 simulator/GDB register numbering across multiple SH-family variants.
- Important symbols: large enum for SH1/2/3/4 core regs, FP regs, banked regs, DSP regs, and SH64-specific register constants plus SH64 count constants.
- Integration role: shared numbering across simulator/debugger, with enough variant coverage for many SH-family cores.
- Risks/study notes: one header spans heterogeneous architectures and variants; not every enum member exists on every CPU; code must select the relevant subset carefully rather than iterating blindly to enum max.
