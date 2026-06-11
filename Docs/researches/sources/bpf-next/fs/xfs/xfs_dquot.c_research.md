# Research: sources/bpf-next/fs/xfs/xfs_dquot.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_dquot.c`
- Purpose: core quota object management: in-core dquot allocation/caching, disk read/allocation, limit/timer adjustment, buffer attachment for flush, and flush-to-disk logic.
- Important symbols: lifecycle/cache functions (`xfs_dquot_alloc`, `xfs_qm_dqread`, `xfs_qm_dqget`, `xfs_qm_dqget_inode`, `xfs_qm_dqrele`), disk helpers (`xfs_dquot_disk_read`, `xfs_dquot_disk_alloc`, `xfs_dquot_from_disk`, `xfs_dquot_to_disk`), and flush helpers (`xfs_dquot_attach_buf`, `xfs_dquot_use_attached_buf`, `xfs_qm_dqflush`).
- Dependencies/configuration: tied to quota inodes, bmap/extents, log/AIL, buffer items, health tracking, and CRC/bigtime feature flags. Uses radix tree + LRU for cache management and multiple lock classes for user/group/project quota locks.
- Integration role: sits between quota accounting and persistent quota metadata. It can allocate missing on-disk quota clusters, initialize dquot blocks transactionally, and keep attached buffers around to make reclaim-context flushes safe.
- Risks: many race-sensitive paths intentionally drop inode locks around disk I/O and then revalidate state. V4/V5 dquot type matching differs, especially for root group/project defaults. Flush correctness depends on qflush completion, AIL coordination, and attached buffer lifetime.
