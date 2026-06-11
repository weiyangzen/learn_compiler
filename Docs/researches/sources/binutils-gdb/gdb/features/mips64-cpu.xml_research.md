# Research: sources/binutils-gdb/gdb/features/mips64-cpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips64-cpu.xml`
64-bit MIPS integer register schema, widening `r0`-`r31`, `lo`, `hi`, and `pc` to 64 bits while keeping familiar register numbering. It forms the base feature for 64-bit Linux and DSP descriptions. Study note: the architecture tag in higher-level XML still says `mips`, so width distinction comes entirely from the included feature set.
