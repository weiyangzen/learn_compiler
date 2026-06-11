# Research: sources/binutils-gdb/gdb/features/mips-fpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips-fpu.xml`
Defines the 32-bit MIPS floating-point register file as 32 `ieee_single` registers plus `fcsr` and `fir`. It integrates as the standard scalar FPU feature in 32-bit MIPS descriptions. Risk/study point: `fcsr`/`fir` have no explicit type beyond grouping, so tooling typically treats them as integer control words rather than FP values.
