# Research: sources/bpf-next/drivers/block/drbd/drbd_bitmap.c

Source group: `group-001060-fb369c4716f1`
Grouped report: `Docs/researches/groups/group-001060-fb369c4716f1_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_bitmap.c`
- Purpose: Manages DRBD’s in-memory and on-disk dirty/out-of-sync bitmap, including resize, bit operations, full/partial bitmap I/O, and per-page writeout tracking.
- Important symbols/config: `struct drbd_bitmap` stores bitmap pages, lock state, set-bit count, resize serialization, and page writeout hints; page-private flag bits (`BM_PAGE_IO_LOCK`, `BM_PAGE_NEED_WRITEOUT`, `BM_PAGE_LAZY_WRITEOUT`, etc.) drive async I/O policy; public APIs include `drbd_bm_resize`, `drbd_bm_read/write*`, `drbd_bm_set_bits`, `drbd_bm_clear_bits`, `drbd_bm_total_weight`, and find/test/count helpers.
- Dependencies: highmem page mapping, bio-based metadata I/O, DRBD local-disk lifetime helpers, mempools/biosets, and bitmap bit operations with explicit little-endian layout. Many functions assume metadata layout from `device->ldev->md`.
- Integration role: the bitmap is the authoritative resync/out-of-sync map used by activity-log code, resync code, and attach/resize flows. It also persists state to the metadata device and supports lazy or hinted writeout to reduce metadata traffic.
- Risks: cross-architecture bit/word/page math is complex and explicitly carries 32-bit/64-bit caveats; resizing while preserving semantics is delicate; many routines are intentionally “inherently racy” unless protected by higher-level locking; metadata page-private flags are overloaded for both indexing and I/O state; partial-page on-disk bitmap boundaries must be handled precisely.
- Study notes: understand the invariants around `bm_set`, `bm_bits`, and little-endian in-memory layout first. Then read `drbd_bm_resize()`, `bm_rw()`, and `__bm_change_bits_to()`; those three explain most of capacity management, persistence, and mutation semantics.
