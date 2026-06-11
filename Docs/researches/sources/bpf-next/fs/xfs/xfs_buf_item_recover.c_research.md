# Research: sources/bpf-next/fs/xfs/xfs_buf_item_recover.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_buf_item_recover.c`
- Purpose: implements log recovery for buffer log items, including cancel-record tracking, replay ordering, LSN-based replay skipping, and post-recovery buffer type verification.
- Important symbols: cancel-table helpers (`xlog_add_buffer_cancelled`, `xlog_put_buffer_cancelled`, `xlog_is_buffer_cancelled`), recovery entrypoints (`xlog_recover_buf_commit_pass1`, `xlog_recover_buf_commit_pass2`), and type-specific replay helpers (`xlog_recover_do_reg_buffer`, `_do_inode_buffer`, `_do_dquot_buffer`, `_do_primary_sb_buffer`).
- Dependencies/configuration: uses XFS magic numbers and per-buffer ops across AG, btree, inode, dir/attr, quota, superblock, and rt metadata; RT handling is conditional on `CONFIG_XFS_RT`; behavior changes on CRC-enabled filesystems via LSN/UUID checks.
- Integration role: pass1 records cancellations; pass2 replays uncancelled items in reordered phases. Recovery also seeds verifier/writeback state by attaching `b_ops` and sometimes a temporary `xfs_buf_log_item`.
- Risks: replay correctness hinges on cancel-table refcounts, magic-number classification, and `current_lsn` comparisons. Inode-buffer recovery intentionally replays only `di_next_unlinked`, so misunderstanding `XFS_BLF_INODE_BUF` semantics would corrupt recovery. Primary superblock replay mutates in-core mount geometry mid-recovery.
