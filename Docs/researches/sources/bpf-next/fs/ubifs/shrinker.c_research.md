# Research: sources/bpf-next/fs/ubifs/shrinker.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/shrinker.c`
- Purpose: implements the global UBIFS VM shrinker that reclaims clean TNC znodes across all mounted UBIFS instances.
- Key symbols/config: global `ubifs_infos` list, `ubifs_infos_lock`, `ubifs_clean_zn_cnt`, `shrinker_run_no`; main workers are `shrink_tnc()`, `shrink_tnc_trees()`, `kick_a_thread()`, `ubifs_shrink_count()`, `ubifs_shrink_scan()`.
- Dependencies/integration: operates on TNC state under `c->umount_mutex` and `c->tnc_mutex`; uses level-order traversal (`ubifs_tnc_levelorder_next()`) and subtree destruction (`ubifs_destroy_tnc_subtree()`); interacts with commit state via `kick_a_thread()` when only dirty znodes exist.
- Risks: correctness depends on lock ordering and skip behavior during unmount or commit contention; `cnext` znodes are intentionally not reclaimed because commit owns them; the global clean-znode counter may transiently go negative, so count reporting clamps to at least 1.
- Study notes: reclaim policy is age-based (`OLD_ZNODE_AGE`, `YOUNG_ZNODE_AGE`) and frees whole clean subtrees for lower traversal overhead; list rotation via `list_move_tail()` provides fairness across mounted volumes.
