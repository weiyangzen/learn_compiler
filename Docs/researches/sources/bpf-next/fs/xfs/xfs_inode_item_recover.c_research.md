# Research: sources/bpf-next/fs/xfs/xfs_inode_item_recover.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_inode_item_recover.c`
- Purpose: log-recovery code for inode items during XFS replay. `xlog_inode_item_ops` wires inode-specific readahead and commit handlers into generic log recovery.
- Important symbols: `xlog_recover_inode_ra_pass2` issues inode-buffer readahead from either native or 32-bit log formats; `xlog_recover_inode_commit_pass2` is the main replay path; `xfs_log_dinode_to_disk*` converts log-format dinodes to on-disk dinodes, including `bigtime` and 64-bit extent count handling.
- Integration/dependencies: uses buffer I/O and delayed writeback (`xfs_buf_read`, `xfs_buf_delwri_queue`), dinode verification/CRC, BMBT and realtime metadata root conversion, and replay-time cancellation checks. It also depends on inode-item format conversion for legacy log records.
- Risks: replay must not trust logged dinode LSNs, so it writes `current_lsn`; it skips replay if the on-disk v3 inode LSN is newer. The owner-change path reconstructs an inode manually because recovery cannot safely use `xfs_iget` or run transactions. Corruption checks around mode/format, fork offsets, extent counts, and post-recovery verification are critical.
- Study notes: `xfs_recover_inode_owner_change` exists specifically for swapext-style owner reparenting on CRC filesystems, and operates from a recovered `xfs_dinode` plus a recovery buffer list instead of a transaction.
