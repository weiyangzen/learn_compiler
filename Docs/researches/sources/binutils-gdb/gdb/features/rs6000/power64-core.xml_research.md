# Research: sources/binutils-gdb/gdb/features/rs6000/power64-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power64-core.xml`
64-bit POWER core register schema with widened GPRs, `pc`, `msr`, `lr`, `ctr`, but still 32-bit `cr` and `xer`. It is the base feature for 64-bit PowerPC/POWER targets. Study note: mixed-width control registers are intentional and reflect architecture, not schema inconsistency.
