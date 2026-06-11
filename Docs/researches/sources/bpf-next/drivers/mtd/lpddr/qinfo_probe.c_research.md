# Research: sources/bpf-next/drivers/mtd/lpddr/qinfo_probe.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/lpddr/qinfo_probe.c`
- PFOW/QINFO probe driver that reads the LPDDR query tables, populates `struct qinfo_chip`, builds `struct lpddr_private`, and hands off to `lpddr_cmdset()`. Important symbols are `qinfo_array`, `lpddr_info_query()`, `lpddr_chip_setup()`, `lpddr_probe_chip()`, and the registered `mtd_chip_driver lpddr_chipdrv`.
- It depends on `map_info`, PFOW register definitions, and the LPDDR command-set constructor. Risks/study notes: the probe path uses boolean success/failure instead of richer errno flow, leaks are possible on some failure paths after allocating `qinfo`, and the probe is limited to a single PFOW window assumption (`map->pfow_base + 0x1000 < map->size`).
