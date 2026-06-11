# Research: sources/bpf-next/fs/xfs/scrub/cow_repair.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/cow_repair.c`
- Purpose: repairs in-core CoW fork mappings by replacing unwritten staging extents whose on-disk refcount/rmap state is missing, shared, or cross-linked.
- Core state: `struct xrep_cow` tracks bad file-offset ranges (`xoff_bitmap`), old blocks to reap later (`xfsb_bitmap` or `xrtb_bitmap`), the current CoW extent record, and refcount scan position (`irec_startbno`, `next_bno`).
- Detection path: `xrep_cow_find_bad` and `xrep_cow_find_bad_rt` scan refcountbt and rmapbt for each unwritten CoW extent, marking file ranges that are shared, missing `XFS_REFC_DOMAIN_COW` staging records, or covered by non-`OWN_COW` rmaps.
- Repair path: `xrep_cow_replace_range` allocates replacement staging extents with `xrep_cow_alloc` or `_alloc_rt`, rewrites the in-core extent list via `xrep_cow_replace_mapping`, commits deferred refcount work, and remembers old blocks for later reaping.
- Dependencies: uses AG or realtime-group repair setup (`xrep_ag_init`, `xrep_rtgroup_init`), bitmap helpers, refcount/rmap query APIs, deferred-ops completion, and reap helpers for old blocks.
- Integration role: this is a specialized repair for `XFS_COW_FORK`; it does not rebuild an on-disk btree, but instead reconciles volatile inode state against authoritative shared-block metadata.
- Risks: written CoW extents and delalloc extents are intentionally skipped because they cannot be safely remapped here; big realtime allocation files are unsupported; repair correctness depends on holding inode locks so mappings do not change mid-scan.
- Study notes: the design assumes refcountbt owns CoW staging extents on disk, so inode fork state is repaired to match refcount/rmap reality, not vice versa.
