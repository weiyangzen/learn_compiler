# Research: sources/binutils-gdb/gdb/features/mips-cpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips-cpu.xml`
Defines the 32-bit MIPS integer register file, including `r0`-`r31`, `lo`, `hi`, and `pc`, with hard-coded architectural numbering. Its role is the base CPU feature on which CP0/FPU/DSP/Linux layers are stacked. Risk is legacy compatibility pressure: numbering must not change because remote stubs and older tools depend on these positions.
