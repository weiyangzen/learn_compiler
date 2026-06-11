# Research: sources/bpf-next/drivers/mtd/parsers/ofpart_linksys_ns.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/ofpart_linksys_ns.c`
Purpose: Linksys Northstar quirk hook that renames compatible firmware partitions to `"firmware"` or `"backup"` based on NVRAM `bootpartition`. Important symbols: `NVRAM_BOOT_PART`, `ofpart_linksys_ns_bootpartition()`, `linksys_ns_partitions_post_parse()`. Dependencies/integration: uses `bcm47xx_nvram_getenv()` and `kstrtoint()`, called from `ofpart_core.c` for compatible `"linksys,ns-partitions"`. Risks/study notes: parse/get failures only warn and default to boot partition `0`, so naming remains deterministic but may not reflect real bootloader state.
