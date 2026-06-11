# Research: sources/bpf-next/fs/xfs/libxfs/xfs_alloc_btree.h

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_alloc_btree.h`
- Purpose: declarations and address/layout macros for free-space btree blocks.
- Important symbols: `XFS_ALLOC_BLOCK_LEN` abstracts v4/v5 header size; `XFS_ALLOC_REC_ADDR`, `XFS_ALLOC_KEY_ADDR`, and `XFS_ALLOC_PTR_ADDR` compute on-disk structure addresses; public prototypes expose cursor creation, staged-root commit, max-record calculations, and cache init/destruction.
- Dependencies: depends on on-disk alloc-btree record/key/pointer layout types and mount CRC feature detection.
- Integration role: shared by kernel and userspace-style libxfs consumers that need to interpret or build bnobt/cntbt blocks.
- Risks: address macros are ABI-sensitive; any misunderstanding of block header size or record packing would corrupt on-disk trees.
- Study notes: this header is primarily useful while reading `xfs_alloc_btree.c` and AG header initialization code that seeds free-space btree roots.
