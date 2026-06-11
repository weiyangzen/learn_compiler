# Research: sources/bpf-next/drivers/mtd/mtdpstore.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/mtdpstore.c`
- Purpose: pstore/blk backend over an MTD partition, exposing persistent dmesg records with normal read/write/erase paths and a reduced panic-write path.
- Important symbols/config: global `oops_cxt` tracks `pstore_blk_config`, `pstore_device_info`, target `mtd`, and three bitmaps: `usedmap`, `rmmap`, `badmap`. Core callbacks are `mtdpstore_read()`, `mtdpstore_write()`, `mtdpstore_erase()`, and `mtdpstore_panic_write()`. `mtdpstore_notify_add()` validates partition size, erase size, and `kmsg_size` alignment before `register_pstore_device()`.
- Dependencies/integration: uses MTD APIs (`mtd_read`, `mtd_write`, `mtd_erase`, `mtd_block_isbad`, `mtd_panic_write`) plus pstore/blk config/device registration. Device discovery is via `register_mtd_user()` notifier and either MTD index or name matching from `pstore_blk_get_config()`.
- Risks: `mtdpstore_flush_removed_do()` reads a whole eraseblock into `buf` but writes back each zone from the same unadvanced `buf` pointer, so later zones would be restored with the first zone’s contents. `mtdpstore_is_empty()` only checks up to `min(size, writesize / 4)` bytes, so non-`0xFF` data later in the record can be misclassified as empty. `badmap` is relied on for panic writes because no bad-block query is attempted there.
- Study notes: lazy erase behavior is central: unlink marks zones unused, erases immediately only when the whole eraseblock becomes free, otherwise defers cleanup until device removal. `mtdpstore_security()` proactively ensures at least one writable zone exists for future panic logging.
