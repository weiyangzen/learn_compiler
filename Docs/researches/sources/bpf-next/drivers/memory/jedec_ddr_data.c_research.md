# Research: sources/bpf-next/drivers/memory/jedec_ddr_data.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/jedec_ddr_data.c`
- Purpose: concrete JEDEC LPDDR2 addressing/timing tables plus a manufacturer-ID-to-string helper.
- Important symbols/config: exported `lpddr2_jedec_addressing_table`, `lpddr2_jedec_timings`, `lpddr2_jedec_min_tck`, and `lpddr2_jedec_manufacturer()`.
- Dependencies/integration: serves as fallback/default data for `emif.c` and `of_memory.c`.
- Risks/study notes: `NUM_DDR_ADDR_TABLE_ENTRIES` is 11 but only 10 explicit LPDDR2 addressing initializers are present, so the last element is zero-filled; callers must avoid assuming complete density coverage beyond the visible JEDEC entries.
