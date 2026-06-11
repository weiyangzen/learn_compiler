# Research: sources/bpf-next/drivers/mtd/parsers/afs.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/parsers/afs.c`
- Purpose/integration: ARM Firmware Suite partition parser registered as `mtd_part_parser "afs"` with OF match `"arm,arm-firmware-suite"`; detects AFS v1/v2 footers per eraseblock, validates checksums, and emits MTD partitions from embedded image metadata.
- Dependencies/risks/study: depends on raw `mtd_read()`, `mtd_partition`, and eraseblock-aligned scanning; study `afs_parse_v1_partition()` vs `afs_parse_v2_partition()` because v2 checksum/padding handling is architecture-sensitive and the v2 loop appears to overwrite one `part` entry per region rather than emit multiple entries, which is a potential behavioral limitation/bug.
