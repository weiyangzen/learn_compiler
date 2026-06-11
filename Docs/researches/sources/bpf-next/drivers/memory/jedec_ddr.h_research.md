# Research: sources/bpf-next/drivers/memory/jedec_ddr.h

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/jedec_ddr.h`
- Purpose: JEDEC-oriented shared definitions for DDR/LPDDR types, density encodings, timing structures, mode-register constants, and manufacturer IDs.
- Important symbols/config: density/type/io-width enums, LPDDR2 MR4 temperature codes, `struct lpddr2_addressing`, `struct lpddr2_timings`, `struct lpddr2_min_tck`, LPDDR3 timing/min-tck structures, JEDEC table externs.
- Dependencies/integration: core schema header for `emif.c`, `of_memory.c`, and `jedec_ddr_data.c`.
- Risks/study notes: many drivers convert DT-readable values into these compact encodings manually; incorrect density/io-width conversion will propagate into timing and addressing lookups.
