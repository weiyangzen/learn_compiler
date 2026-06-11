# Research: sources/bpf-next/drivers/soc/aspeed/aspeed-socinfo.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/aspeed/aspeed-socinfo.c`
- Purpose: early SoC identification for ASPEED BMCs.
- Important symbols: `rev_table[]`, `siliconid_to_name()`, `siliconid_to_rev()`, and `aspeed_socinfo_init()` registering a `soc_device`.
- Dependencies/config: direct DT-compatible node lookup for `"aspeed,silicon-id"`, MMIO mapping, optional second resource for a 64-bit chip ID, `SOC_BUS`.
- Integration role: exposes family/revision/serial information very early (`early_initcall`).
- Risks: code assumes the compatible node exists before checking `of_device_is_available(np)`; the visible snippet does not guard `np == NULL` first.
- Study notes: `soc_id` is the raw silicon ID string, while `family` and `revision` are derived human-readable fields.
