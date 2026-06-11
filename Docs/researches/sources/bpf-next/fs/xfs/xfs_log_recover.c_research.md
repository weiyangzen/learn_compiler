# Research: sources/bpf-next/fs/xfs/xfs_log_recover.c

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_log_recover.c`
Purpose: mount-time XFS log recovery. It discovers log head/tail, detects partial/torn writes, replays committed transactions in two passes, then finishes deferred-intent and inode-unlink cleanup.

Important symbols/configuration:
- Low-level log I/O helpers: `xlog_verify_bno`, `xlog_alloc_buffer`, `xlog_do_io`, `xlog_bread`, `xlog_bwrite`.
- Head/tail discovery: `xlog_find_zeroed`, `xlog_find_head`, `xlog_find_tail`, `xlog_find_cycle_start`, `xlog_find_verify_log_record`.
- Integrity handling: `xlog_header_check_*`, `xlog_verify_head`, `xlog_verify_tail`, `xlog_valid_rec_header`, `xlog_recover_process` CRC path.
- Replay engine: `xlog_do_recovery_pass`, `xlog_do_log_recovery`, transaction assembly via `xlog_recover_*trans*` and `xlog_recover_process_ophdr`.
- Post-replay cleanup: `xlog_recover_process_intents`, `xlog_recover_process_iunlinks`, `xfs_reflink_recover_cow`.
- Item dispatch is table-driven through `xlog_recover_item_ops[]`.

Dependencies/integration:
- Deeply coupled to XFS log format, mount state, AIL, buffer cache, transactions, defer ops, quota, inode cache, reflink, AGI/unlinked inode handling.
- Main entrypoints are `xlog_recover`, `xlog_recover_finish`, and `xlog_recover_cancel`; these are part of the mount/log startup path.

Risks:
- Wraparound math and sector alignment are subtle; many helpers assume log-relative block arithmetic is exact.
- Recovery tolerates legacy cases (IRIX headers, zero CRC mkfs records, old padding bug), which complicates corruption detection.
- Partial transaction assembly across op headers and records is error-prone; freeing/commit ordering matters.
- Replay failures can leave delayed-write buffers or deferred intents around, so shutdown/cancel paths are critical.

Study notes:
- Follow the control flow `xlog_recover -> xlog_find_tail -> xlog_do_recover -> xlog_recover_finish`.
- Distinguish the three passes: head/tail verification, recovery pass1/pass2, then deferred-intent/iunlink cleanup.
- The “torn write” policy is CRC-based and bounded by `XLOG_MAX_ICLOGS`, not a generic corruption proof.
