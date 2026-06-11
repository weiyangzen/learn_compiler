# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-601.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-601.c`
Generated PowerPC 601 description. Key special case is that the core feature includes extra register `mq` at regnum `124`, reflecting pre-standard POWER/601 differences, followed by FPU, OEA, and a small `601` feature. The main risk is assuming `org.gnu.gdb.power.core` is uniform across processors; 601 intentionally bends that assumption.
