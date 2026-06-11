# Research: sources/bpf-next/drivers/mtd/parsers/ofpart_bcm4908.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/ofpart_bcm4908.c`
Purpose: BCM4908 fixed-partition quirk hook that renames firmware nodes based on bootloader parameter `NAND_RFS_OFS`. Important symbols: `BLPARAMS_FW_OFFSET`, `bcm4908_partitions_fw_offset()`, `bcm4908_partitions_post_parse()`. Dependencies/integration: reads root DT property `brcm_blparms`, parses `key=value` strings with `kstrtoul()`, invoked by `ofpart_core.c` when compatible `"brcm,bcm4908-partitions"` is used. Risks/study notes: only renames partitions already parsed from DT, failure to find/parse offset falls back to naming the first compatible partition `"firmware"`.
