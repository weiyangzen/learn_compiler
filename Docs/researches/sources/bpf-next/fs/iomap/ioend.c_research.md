# Research: sources/bpf-next/fs/iomap/ioend.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/ioend.c`
Purpose: manages `iomap_ioend` lifecycle for buffered writeback, buffered read completion, direct-I/O ioend completion, merging, sorting, splitting, and batched completion work. Important symbols: global `iomap_ioend_bioset`, `iomap_init_ioend()`, `iomap_add_to_ioend()`, `iomap_ioend_writeback_submit()`, `iomap_finish_ioends()`, `iomap_ioend_try_merge()`, `iomap_split_ioend()`. Dependencies/integration: integrates with writeback contexts, bios, integrity payloads, fserror reporting, per-superblock workqueues, and `iomap_finish_ioend_direct()` from direct I/O. Risks/study notes: append/EOF clamping logic is subtle and prevents stale-zero exposure; failed buffered writes are deferred to a workqueue to avoid lock nesting; merging/splitting correctness depends on logical and physical contiguity plus flag compatibility.
