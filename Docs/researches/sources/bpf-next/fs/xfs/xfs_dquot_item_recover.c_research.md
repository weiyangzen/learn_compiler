# Research: sources/bpf-next/fs/xfs/xfs_dquot_item_recover.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_dquot_item_recover.c`
- Purpose: recovery handlers for dquot log items and quotaoff records.
- Important symbols: `xlog_recover_dquot_ra_pass2`, `xlog_recover_dquot_commit_pass2`, `xlog_recover_quotaoff_commit_pass1`, plus exported `xlog_dquot_item_ops` / `xlog_quotaoff_item_ops`.
- Dependencies/configuration: recovery depends on mount-time quota flags (`m_qflags`), quotaoff flags accumulated in `log->l_quotaoffs_flag`, dquot verifiers, and CRC-era LSN skipping.
- Integration role: pass1 quotaoff records suppress later dquot replay by type; pass2 dquot replay reads the target buffer, optionally skips based on ondisk `dd_lsn`, copies recovered `xfs_disk_dquot`, rechecks checksum/structure, and queues delayed writeback.
- Risks: replay assumes the target dquot block already exists and verifies cleanly before overwrite. Incorrect quota flag handling would either drop necessary recovery or replay into disabled quota state.
