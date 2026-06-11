# Research: sources/bpf-next/drivers/memory/of_memory.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/of_memory.c`
- Purpose: OpenFirmware parsing helpers for LPDDR2/LPDDR3 timings, min-tck values, and LPDDR2 chip identification.
- Important symbols/config: `of_get_min_tck()`, `of_get_ddr_timings()`, `of_lpddr3_get_min_tck()`, `of_lpddr3_get_ddr_timings()`, `of_lpddr2_get_info()`; helpers aggregate child timing nodes by compatible string.
- Dependencies/integration: uses JEDEC defaults/types from `jedec_ddr.h`; exported for DDR drivers such as `emif.c`.
- Risks/study notes: fallback policy is inconsistent across families (`LPDDR2` often falls back to defaults, `LPDDR3` often returns `NULL`); the `ret |= of_property_read_*()` style only tells “something failed”, not what; manufacturer inference scans `compatible` strings heuristically.
