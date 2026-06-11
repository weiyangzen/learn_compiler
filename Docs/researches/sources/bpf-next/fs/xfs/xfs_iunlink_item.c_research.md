# Research: sources/bpf-next/fs/xfs/xfs_iunlink_item.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iunlink_item.c`
- Purpose: transaction log item for ordered updates to on-disk unlinked-inode pointers (`di_next_unlinked`).
- Important symbols: `xfs_iunlink_log_inode` creates and attaches the item; `xfs_iunlink_item_precommit` performs the actual dinode-buffer update during precommit; `xfs_iunlink_log_dinode` validates the old pointer, writes the new one, recalculates CRC, and logs only the affected field range.
- Integration/dependencies: hooks into transaction item infrastructure, per-ag reference management, inode-buffer mapping, and dinode CRC verification.
- Risks: list integrity depends on `old_agino` matching the on-disk field exactly; mismatch is treated as corruption. The code avoids relogging stale inode-cluster buffers so inode-freeing transactions do not accidentally clear stale state.
- Study notes: this is a deferred-ordering mechanism, not a general inode log item. It exists so inode-cluster buffer logging happens at the right transaction phase.
