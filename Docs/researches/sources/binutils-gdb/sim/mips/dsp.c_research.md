# Research: sources/binutils-gdb/sim/mips/dsp.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/dsp.c`
- Purpose: publishes register-number lookup tables for MIPS DSP accumulator low/high registers.
- Important symbols/configuration: `DSPLO_REGNUM[4]` and `DSPHI_REGNUM[4]` map accumulator indices to architectural register IDs like `AC0LOIDX`.
- Dependencies/integration: relies on `sim-main.h`-provided MIPS register definitions/macros; likely used by DSP ASE instruction semantics elsewhere.
- Risks/study notes: simple data-only file, but the table contents are ABI-visible to any code indexing DSP accumulators.
