# Research: sources/bpf-next/include/linux/mtd/qinfo.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/qinfo.h`
- Purpose: LPDDR/QINFO support types used by map-based LPDDR flash command sets.
- Key symbols: `struct lpddr_private`, `struct qinfo_query_info`, `struct qinfo_chip`, manufacturer/device fixup IDs, `lpddr_build_cmd()`, `CMD()`/`CMDVAL()` macros, `lpddr_cmdset()`.
- Dependencies/integration: builds on `map.h`, `flashchip.h`, `mtd.h`, and partition support; pairs with `pfow.h` for LPDDR command submission. Risk/study notes: `lpddr_private` uses a flexible counted array of `flchip`, so allocation size and `numchips` must stay consistent.
