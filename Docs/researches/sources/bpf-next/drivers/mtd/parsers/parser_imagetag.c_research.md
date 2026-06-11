# Research: sources/bpf-next/drivers/mtd/parsers/parser_imagetag.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/parser_imagetag.c`
Purpose: parser for Broadcom BCM963xx CFE imagetag layouts, splitting a firmware region into `kernel` and `rootfs`. Important symbols: `bcm963xx_read_imagetag()` with CRC check, ASCII numeric field parsing from `struct bcm_tag`, `rootfs_first` handling for Broadcom vs OpenWrt layouts. Dependencies/integration: requires a parent partition typed as `"bcm963xx-imagetag"`, uses `crc32_le()`, tag constants from `<linux/bcm963xx_tag.h>`, and OF compatible `"brcm,bcm963xx-imagetag"`. Risks/study notes: layout inference assumes either rootfs or kernel immediately follows the tag, `sparelen` is only merged into rootfs in one layout, and all address/length fields are trusted after string-to-int conversion.
