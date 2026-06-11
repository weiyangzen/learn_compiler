# Research: sources/bpf-next/fs/gfs2/quota.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/quota.c`
- Purpose: Cluster-aware quota caching, local delta accumulation, periodic sync to on-disk quota files, quota lock/LVB refresh, shrinker support, and quotactl handlers.
- Important symbols/configuration: global cache/hash/shrinker state `qd_hash_table`, `gfs2_qd_lru`, `gfs2_qd_shrinker_*`; object lifecycle `qd_get/put`, `slot_get/put`, `bh_get/put`; sync path `qd_grab_sync`, `do_sync`, `gfs2_quota_sync`; enforcement path `gfs2_quota_lock`, `gfs2_quota_check`, `gfs2_quota_change`, `gfs2_quota_unlock`; worker thread `gfs2_quotad`; quotactl ops `gfs2_quotactl_ops`.
- Dependencies: quota glocks and LVBs, local quota-change file `sd_qc_inode`, quota file `sd_quota_inode`, transaction/block allocation helpers, list_lru/shrinker infrastructure, VFS quota APIs.
- Integration role: Implements GFS2’s distributed quota model: transactions write per-node deltas locally, `quotad` periodically folds them into the shared quota file, and glock LVBs cache current quota records for fast checks.
- Risks: Multi-level locking (`qd_lock`, bucket lock, lockref lock, bitmap lock, LRU state) is intricate. Correctness depends on synchronizing in-memory `qd_change`, local qc slots, and shared quota-file updates without leaks or duplicate identifiers. Error handling on quota-file writes feeds into log withdrawal paths.
- Study notes: The key design choice is eventual synchronization, not immediate centralized updates. `do_qc` mutates the local per-node quota-change slot; `do_sync` is what folds accumulated deltas into the global quota file.
