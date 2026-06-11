# Research: sources/binutils-gdb/gas/config/te-aix.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-aix.h`
AIX environment selector: `TE_AIX` plus `obj-format.h`. This is configuration-only glue for platform-specific conditionals in other GAS code. Study value is mainly to find where `TE_AIX` alters assembler behavior.
