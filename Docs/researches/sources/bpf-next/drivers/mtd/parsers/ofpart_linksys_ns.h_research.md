# Research: sources/bpf-next/drivers/mtd/parsers/ofpart_linksys_ns.h

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/ofpart_linksys_ns.h`
Purpose: conditional declaration header for the Linksys Northstar post-parse hook. Integration role: keeps `ofpart_core.c` buildable only when `CONFIG_MTD_OF_PARTS_LINKSYS_NS` is enabled. Study note: same pattern as BCM4908 header.
