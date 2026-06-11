# Research: sources/binutils-gdb/gdb/features/mips-dsp.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips-dsp.xml`
Schema for MIPS DSP extension state: extra HI/LO accumulators (`hi1`/`lo1`..`hi3`/`lo3`) plus `dspctl`. It is designed as an optional extension layered on the base MIPS register model. Study note: all regs are 32-bit here, so this file is the 32-bit DSP flavor; 64-bit counterparts live separately.
