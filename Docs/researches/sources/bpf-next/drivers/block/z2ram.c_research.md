# Research: sources/bpf-next/drivers/block/z2ram.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/z2ram.c`
Purpose: Amiga-specific RAM-disk block driver exposing Zorro II RAM, Chip RAM, or selected memory-list entries as block devices under major `Z2RAM_MAJOR`. Important symbols: global `z2ram_map` translation table, `z2_open()` lazy backing-memory acquisition, `z2_queue_rq()` direct memcpy I/O, helper collectors `get_z2ram()`/`get_chipram()`, and `z2ram_register_disk()`. Dependencies/integration: tied to Amiga/m68k platform helpers (`zorro_unused_z2ram`, `amiga_chip_alloc/free`, `m68k_memory`, `z_remap_nocache_nonser`), blk-mq single-queue setup, and gendisk registration for eight minors representing different memory sources.

Risks/study notes: only one backing selection can be active at a time (`current_device`), enforced at open time with a global mutex, so multi-device concurrency is intentionally restricted. I/O path uses `bio_data(req->bio)` and `blk_rq_cur_bytes()` rather than iterating all segments, so the visible code assumes very simple request layout; that is a point worth validating against surrounding block-layer expectations. Cleanup is incomplete for remapped memory (`z2_release()` says `FIXME: unmap memory`), so lifetime and mapping correctness are the main areas to scrutinize.
