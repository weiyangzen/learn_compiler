# Research: sources/bpf-next/fs/xfs/xfs_bio_io.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_bio_io.c`
- Purpose: simple block-device read/write helper for raw metadata I/O buffers, with explicit support for vmalloc-backed buffers.
- Important symbols: `xfs_rw_bdev`; helper `bio_max_vecs`.
- Dependencies: block layer bio APIs, `bdev_rw_virt`, vmalloc detection and cache invalidation.
- Integration role: low-level utility for direct block-device transfers outside the normal XFS buffer-cache path.
- Risks: vmalloc path chains bios until the whole range is covered; read path must invalidate vmap cache; metadata/sync flags are always forced.
- Study notes: the fast path bypasses bio construction entirely for non-vmalloc buffers.
