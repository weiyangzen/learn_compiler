# Research: sources/bpf-next/drivers/target/target_core_iblock.c

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_iblock.c`
- Purpose: IBLOCK backend implementation that exports a Linux block device as a target LUN, using bios for data path and optional block-layer PR passthrough.
- Important symbols/configuration: lifecycle via `iblock_alloc_device()`, `iblock_configure_device()`, `iblock_destroy_device()`, `iblock_free_device()`; I/O core is `iblock_execute_rw()` with `iblock_req` completion tracking, `iblock_get_bio()`, `iblock_bio_done()`, and `iblock_submit_bios()`; sync/unmap/write-same handlers map to block-layer operations; configfs parameters are `udev_path=`, `readonly=`, `exclusive=`, with ignored `force=` for compatibility.
- Dependencies/configuration: uses block layer APIs (`bdev_file_open_by_path`, `bio_alloc_bioset`, `submit_bio`, discard/zeroout, integrity payloads), SBC parsing, and block PR ops (`pr_register`, `pr_reserve`, `pr_read_keys`, etc.) when passthrough is enabled.
- Integration role: high-performance block backend for target core. It exposes block-queue characteristics into `se_dev_attrib`, supports plugging for batching, and can map native block integrity / PR capabilities upward.
- Risks: the RW loop assumes `bio_add_page()` will eventually accept each SGL entry; the in-code comment notes huge-page-like segment sizing could cause pathological behavior. Completion accounting is subtle: `pending` starts at 2 so the submitter’s final `iblock_complete_cmd(...OK)` drops one reference and bios drop the rest. PR passthrough only works if the underlying block device implements `pr_ops`.
- Study notes: `target_configure_write_atomic_from_bdev()` and integrity probing feed advanced capabilities into `dev_attrib`; WRITE SAME prefers `blkdev_issue_zeroout()` when the payload is all zeroes; `iblock_get_blocks()` rescales capacity when advertised target block size differs from backing logical block size.
