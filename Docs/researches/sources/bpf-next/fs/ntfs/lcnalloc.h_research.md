# Research: sources/bpf-next/fs/ntfs/lcnalloc.h

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/lcnalloc.h`
- Purpose: public interface for NTFS cluster allocation/freeing plus small wrappers that apply locking/memalloc conventions.
- Important symbols: zone constants `MFT_ZONE` / `DATA_ZONE`; declarations for `ntfs_cluster_alloc()`, `__ntfs_cluster_free()`, `ntfs_cluster_free_from_rl_nolock()`. Inline wrappers `ntfs_cluster_free()` and `ntfs_cluster_free_from_rl()` provide the common call paths.
- Dependencies: `attrib.h` for runlist/search-context types and kernel memalloc helpers.
- Integration role: call boundary between attribute-management code and the LCN allocator/free logic.
- Risks: comments make lock preconditions explicit; callers that violate runlist or bitmap lock expectations can corrupt metadata. `ntfs_cluster_free_from_rl()` assumes caller already holds a stable runlist view.
- Study notes: use this header together with `lcnalloc.c` comments; the wrappers document intended calling conventions better than the implementation alone.
