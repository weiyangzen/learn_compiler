# Research: sources/bpf-next/fs/ntfs/bdev-io.c

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/bdev-io.c`
- Purpose: low-level block-device read/write helpers for direct NTFS metadata or raw device access.
- Important symbols/configuration: `ntfs_bdev_read()` reads synchronously from a `block_device`, using `bdev_rw_virt()` for non-vmalloc buffers and BIO chaining for vmalloc buffers; `ntfs_bdev_write()` updates the block device via its page-cache mapping, page by page/folio by folio.
- Dependencies: Linux block layer (`bio_alloc`, `submit_bio_wait`, `bdev_rw_virt`), folio/page-cache APIs, and NTFS logging via `ntfs_error()`.
- Integration role: provides raw I/O primitives that bypass normal file-stream abstraction when the driver needs direct block-device access.
- Risks: read path enforces sector alignment only on `start`, not obviously on `size`; `op` mixes request op and flags in one variable and later compares `op == REQ_OP_READ`, so vmalloc cache invalidation looks easy to miss on the shown code path; write path marks folios dirty but does not itself force writeback.
- Study notes: compare this with normal attribute I/O paths. This file is about block-device plumbing, not NTFS format rules.
