# Research: sources/bpf-next/drivers/mtd/maps/vmu-flash.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/vmu-flash.c`
- Purpose: MTD frontend for Sega Dreamcast VMU memory cards over the Maple bus, exposing one MTD device per VMU partition.
- Key symbols/config: `memcard`, `vmupart`, `mdev_part`, and `vmu_cache` model partition metadata, bus state, and a one-block cache; `maple_vmu_read_block()` and `maple_vmu_write_block()` implement phased Maple transfers with wait queues/timeouts; `vmu_queryblocks()` recursively discovers partitions and registers `mtd_info` instances with custom `_read/_write/_sync`.
- Dependencies/integration/risk: integrates with Maple bus callbacks, async packet submission, hotplug, and MTD registration. Risk is high: busy-state handling is manual, timeout cleanup edits Maple queue internals directly, disconnect/failure paths appear leak-prone, and `vmu_flash_read_char()` returns errors through an `unsigned char`, which can truncate negative errno values.
