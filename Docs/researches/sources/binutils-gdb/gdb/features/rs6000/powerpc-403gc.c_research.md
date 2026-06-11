# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-403gc.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-403gc.c`
Generated description for PowerPC 403GC, structurally like 403 but with extra registers such as `zpr`, `pid`, `sgr`, `dcwr`, `tbhu`, `tblu`. It integrates as a superset of 403-specific state. Main risk is variant confusion: 403 and 403GC share much of the same numbering prefix but diverge later.
