# Research: sources/bpf-next/fs/xfs/libxfs/xfs_refcount.c

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount.c`
- Purpose: implements refcount btree record lookup/update plus the higher-level algorithms that increase/decrease shared-block refcounts, track CoW staging extents, and recover leftover CoW reservations after crash.
- Important symbols: `xfs_refcount_lookup_{le,ge,eq}`, `xfs_refcount_get_rec`, `xfs_refcount_insert`, `xfs_refcount_adjust`, `xfs_refcount_split_extent`, `xfs_refcount_merge_extents`, `xfs_refcount_adjust_extents`, `xfs_refcount_finish_one`, `xfs_rtrefcount_finish_one`, `xfs_refcount_find_shared`, `xfs_refcount_recover_cow_leftovers`.
- Core logic: adjustment is a split/merge/modify pipeline. It first splits records crossing range boundaries, then tries left/center/right merges if post-adjustment refcounts match, then walks interior extents and updates/deletes/inserts synthetic refcount==1 gaps as needed. Shared extents live in `XFS_REFC_DOMAIN_SHARED`; CoW staging extents live in `XFS_REFC_DOMAIN_COW`.
- Dependencies: generic btree cursor APIs, AG/rtgroup geometry validation, deferred intent machinery, extent-free scheduling, reflink/rmap integration (`xfs_rmap_alloc_extent`, `xfs_rmap_free_extent`), transaction log reservation accounting, and trace/error-health helpers.
- Integration role: this is the runtime bridge between reflink semantics and on-disk refcount metadata. Deferred refcount intents created by higher layers are finished here, and CoW allocation/free paths also update rmap state so ownership and refcount views stay aligned.
- Risks: cursor positioning is delicate after delete/update; `xfs_refcount_still_have_space` is explicitly heuristic and controls transaction continuation; CoW records must never merge with shared records; many paths synthesize refcount-1 gaps, so boundary correctness matters; corruption handling is aggressive and marks trees sick on invariant violations.
- Study notes: follow the documented ASCII-art algorithm comments, then trace `xfs_refcount_finish_one` and `xfs_refcount_adjust_cow`; the “domain” bit in startblock encoding is central to understanding why shared and CoW records can coexist in one tree.
