# Research: sources/bpf-next/fs/xfs/xfs_qm.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_qm.c`
- Purpose: core XFS quota manager implementation for mount/unmount lifecycle, dquot cache ownership, quota inode setup, quota attach/detach on inodes, quotacheck, and quota-aware vnode helpers.
- Important symbols: `xfs_qm_init_quotainfo`, `xfs_qm_init_quotainos`, `xfs_qm_mount_quotas`, `xfs_qm_unmount`, `xfs_qm_dqattach_locked`, `xfs_qm_dqdetach`, `xfs_qm_quotacheck`, `xfs_qm_qino_alloc`, `xfs_inode_near_dquot_enforcement`. `xfs_qm_dquot_walk` is the generic radix-tree walker used by purge/flush paths.
- Configuration/feature branches: separate handling for metadir quota files (`xfs_has_metadir`), rtgroups vs legacy realtime quota attachment, bigtime expiry conversion, zoned/realtime restrictions during quota mount, and optional online scrub retention of `qi_dirip`.
- Dependencies: uses mount/sb state, dquot cache APIs, radix tree + `list_lru`, shrinker registration, transaction/log helpers, inodegc flushing, metadata-directory helpers, realtime-group helpers, and buffer verifiers/checksums for quota blocks.
- Integration role: this is the central coordinator between on-disk quota inodes, in-memory dquot lifetime, quota syscalls/quotactl, mount-time consistency repair, and regular inode operations such as create/chown/rename/stat accounting.
- Risks: heavy lock choreography (`qi_tree_lock`, `q_lockref`, `q_qlock`, dq flush lock, inode locks) and explicit dead/refcount transitions make reclaim/purge paths easy to get wrong; quotacheck intentionally tolerates partial corruption and resets counters in bulk, so failures can disable quotas and destroy `m_quotainfo`; several paths temporarily unlock/relock inodes or use best-effort flushing.
- Study notes: follow mount flow first (`xfs_qm_mount_quotas` -> `xfs_qm_init_quotainfo` -> optional `xfs_qm_quotacheck`), then dquot cache lifecycle (`walk`/`purge`/shrinker), then operational helpers (`vqalloc`, `chown`, create attach). The comments around quotacheck and COW-like delayed flushing are high signal.
