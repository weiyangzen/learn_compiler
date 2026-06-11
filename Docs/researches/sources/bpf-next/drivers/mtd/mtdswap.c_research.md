# Research: sources/bpf-next/drivers/mtd/mtdswap.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/mtdswap.c`
- Purpose: exposes an MTD partition as a swap block device with wear leveling, bad-block handling, and garbage collection.
- Important symbols/config: `struct mtdswap_dev` owns page mapping tables (`page_data`, `revmap`), eraseblock metadata (`swap_eb`), RB-tree buckets for clean/used/fragmented/dirty/failing blocks, GC thresholds (`CLEAN_BLOCK_THRESHOLD`, `LOW_FRAG_GC_THRESHOLD`), and module params `partitions`, `spare_eblocks`, `header`. Key paths are `mtdswap_writesect()`, `mtdswap_readsect()`, `mtdswap_discard()`, `mtdswap_gc()`, and OOB marker scan/write helpers.
- Dependencies/integration: built on `mtd_blktrans`; uses page-sized logical sectors over eraseblock-managed NAND-like media, OOB markers for clean/dirty state, debugfs stats, and MTD bad-block / erase / read / write APIs.
- Risks: `mtdswap_wlfreq()` uses unsigned arithmetic with `x = dist - base` after capping `dist <= base`, which underflows and makes the wear-level frequency calculation suspicious. `mtdswap_store_eb()` can first place an eraseblock in `BITFLIP`/`FAILING` and then immediately reclassify it by fragmentation/usage, so health-state bucketing is easy to misread and may be unintentionally overridden. Recovery logic is complex enough that short reads/writes, marker corruption, or repeated retries can strand pages as `BLOCK_ERROR`.
- Study notes: mapping is log-structured: writes always allocate new pages, `revmap` links physical page to swap page, and GC relocates live pages out of victim eraseblocks before erase/reuse. Clean/dirty markers live in OOB, so OOB availability is a hard prerequisite.
