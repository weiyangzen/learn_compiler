# Research: sources/bpf-next/fs/xfs/xfs_trans_dquot.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_trans_dquot.c`
- Purpose: transaction-time quota accounting, reservation, delta application, and optional live-hook notifications for dquot updates.
- Important symbols: join/log helpers `xfs_trans_dqjoin`, `xfs_trans_log_dquot`; per-transaction quota bookkeeping `xfs_trans_mod_dquot`, `xfs_trans_dup_dqinfo`, `xfs_trans_apply_dquot_deltas`, `xfs_trans_unreserve_and_mod_dquots`; reservation APIs `xfs_trans_reserve_quota_bydquots`, `xfs_trans_reserve_quota_nblks`, `xfs_trans_reserve_quota_icreate`; hook support under `CONFIG_XFS_LIVE_HOOKS`.
- Dependencies/config: depends on dquot structures/locks, `tp->t_dqinfo`, quota enablement macros, health/shutdown paths, warning delivery via `quota_send_warning`, and optional hook infrastructure.
- Integration role: records quota deltas inside a transaction, applies them atomically at commit, or unwinds reservations on abort. It also bridges inode activity to user/group/project quotas through `xfs_trans_mod_dquot_byino`.
- Risks: reservation math is intentionally subtle, especially `xfs_apply_quota_reservation_deltas`; abort path only unreserves and discards deltas, so callers must not expect partial application; lock ordering over multiple dquots matters and is centralized in `xfs_trans_dqlockedjoin`.
- Study notes: the quota model distinguishes reservation fields from usage delta fields. The code separately tracks regular blocks, realtime blocks, and inodes, plus “delayed allocation” deltas.
