# Research: sources/bpf-next/drivers/mtd/sm_ftl.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/sm_ftl.c`
Purpose: SmartMedia/xD FTL implementation on top of raw NAND, including media geometry discovery, OOB/LBA decoding, per-zone mapping, one-block write cache, and blktrans export. Important symbols: sysfs vendor attribute creation, `sm_read_lba()`/`sm_write_lba()`, `sm_read_sector()`/`sm_write_sector()`, `sm_init_zone()`, `sm_cache_flush()`, timer/workqueue-based delayed flush, and `sm_ftl_ops`. Dependencies/integration: depends on raw NAND OOB semantics from `sm_common.h`, software Hamming ECC for small-page media, `kfifo` for free-block queues, `mtd_blktrans` lifecycle, and a dedicated `smflush` workqueue. Risks/study notes: correctness hinges on OOB conventions and retry/recheck behavior, writes are journaled by whole-block rewrite through a single cache, media instability flips the device effectively read-only, and zone initialization handles collisions by erasing one contender.
