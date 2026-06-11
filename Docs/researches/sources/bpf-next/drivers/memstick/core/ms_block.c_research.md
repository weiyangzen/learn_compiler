# Research: sources/bpf-next/drivers/memstick/core/ms_block.c

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/memstick/core/ms_block.c`
- Purpose: legacy Sony MemoryStick block driver; implements card init, boot-block parsing, bad-block handling, an FTL (`lba_to_pba_table`, zone/free-block tracking), a page/block write cache, and blk-mq request servicing on top of `memstick_dev`.
- Key symbols/deps/integration: scatterlist helpers (`msb_sg_copy`, `msb_sg_compare_to_buffer`), protocol state machines (`h_msb_read_page`, `h_msb_write_block`, `h_msb_send_command`, reset/parallel switch), media management (`msb_read_boot_blocks`, `msb_ftl_scan`, `msb_update_block`), and queued I/O (`msb_io_work`, `msb_queue_rq`); depends heavily on memstick core register/TPC APIs, blk-mq, timers, workqueues, bitmaps, and IDR.
- Risks/study notes: many paths assume single-threaded I/O state mutation; cache validity is held in a single `unsigned long` bitmap, so page-count assumptions matter; resume path contains suspicious buffer/table checks (`sg_init_table(msb->prealloc_sg, ...)` on the old object and `memcmp(..., logical_block_count)` without `sizeof(u16)`), worth reviewing first if suspend/resume correctness matters.
