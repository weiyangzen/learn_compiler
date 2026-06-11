# Research: sources/binutils-gdb/gdb/features/nds32-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/nds32-core.xml`
Defines the NDS32 core integer register set, including `r0`-`r27`, dedicated `fp`, `gp`, `lp`, `sp`, and `pc`. Pointer and code-pointer typing capture call/data roles for a few architecturally special registers. Integration is as the primary included feature for NDS32 targets; risk is low, but this “core” omits status/control registers, which are in a separate system feature.
