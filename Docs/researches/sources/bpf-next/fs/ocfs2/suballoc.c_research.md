# Research: sources/bpf-next/fs/ocfs2/suballoc.c

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/suballoc.c`
- Purpose: implements OCFS2 suballocation for metadata blocks, inodes, and cluster bitmap space, including reservation, allocation, freeing, validation, stealing from peer slots, and reclaiming empty groups.
- Main flow: reserve via `ocfs2_reserve_*()` -> search/claim via `ocfs2_claim_suballoc_bits()` and `ocfs2_search_chain()/ocfs2_search_one_group()` -> update dinode/group descriptor counts with journaling -> return block/cluster locations. Freeing runs through `_ocfs2_free_suballoc_bits()` and may reclaim whole suballoc groups back to the main bitmap.
- Important symbols: `struct ocfs2_suballoc_result`, `struct ocfs2_alloc_context`, group-descriptor validators, contiguous/discontiguous block-group allocators, steal-slot helpers, and the two-phase inode placement helpers `ocfs2_find_new_inode_loc()` / `ocfs2_claim_new_inode_at_loc()`.
- Dependencies: heavy coupling to journaling, inode locking, system-file lookup, local alloc, truncate log reclaim, metadata ECC/block validation, and metadata cache invalidation (`ocfs2_remove_from_cache`).
- Feature-sensitive logic: discontiguous block groups are gated by `ocfs2_supports_discontig_bg()`, cluster-bitmap allocations track `bg_contig_free_bits`, and some resize-time validation paths intentionally log without forcing readonly.
- Risks: error handling is intricate and spans multiple metadata objects; hint group descriptors may be stale/released and are specially retried; reclaiming a suballoc group into the global bitmap mutates two allocators in one path; several optimizations depend on accurate cached hints (`ac_last_group`, steal slots, chain relinking) and are easy places for subtle corruption bugs if invariants break.
- Study note: the most useful reading path is `ocfs2_reserve_suballoc_bits()` -> `ocfs2_claim_suballoc_bits()` -> `ocfs2_search_chain()` -> `ocfs2_block_group_set_bits()`, then the inverse free path.
