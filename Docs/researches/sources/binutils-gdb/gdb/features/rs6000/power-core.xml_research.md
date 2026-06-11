# Research: sources/binutils-gdb/gdb/features/rs6000/power-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-core.xml`
32-bit POWER core register schema with 32 GPRs and control registers `pc`, `msr`, `cr`, `lr`, `ctr`, `xer`. Important configuration is `pc` fixed at regnum `64`, matching classic GDB PowerPC layouts. It is the foundational include for many rs6000 descriptions; study note is that all GPRs are `uint32`, leaving signedness to higher-level expression semantics.
