# Research: sources/bpf-next/include/linux/lp.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lp.h`
- Purpose: internal parallel-port printer driver definitions.
- Important symbols: magic parport mapping constants, `LP_*` accessor macros into `lp_table`, `struct lp_struct`, printer control-bit definitions, `LP_BUFFER_SIZE`, optional `LP_STATS`.
- Dependencies/integration: uses wait queues, mutexes, UAPI `linux/lp.h`, and parport device structures accessed through `dev->port`.
- Risks/study notes: many macros assume global `lp_table` exists and that `minor` indexes are valid; control bits reflect hardware inversion semantics, which is easy to misread.
