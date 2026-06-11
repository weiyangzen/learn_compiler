# Research: sources/bpf-next/fs/xfs/xfs_qm.h

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_qm.h`
- Purpose: internal quota-manager declarations and the per-filesystem `xfs_quotainfo` definition.
- Important symbols: `struct xfs_quotainfo`, `struct xfs_def_quota`, `xfs_dquot_tree`, `xfs_quota_inode`, `xfs_get_defquota`, `struct xfs_mod_ino_dqtrx_params`, `struct xfs_dquot_acct`, `XFS_DQITER_MAP_SIZE`, `XFS_IS_DQUOT_UNINITIALIZED`.
- Configuration: time-limit defaults are fixed macros; hook-related parameters are always declared here, while live-hook behavior is gated elsewhere.
- Dependencies: includes dquot/dquot-item headers and exposes transaction-log entry points (`xfs_trans_mod_dquot`, `xfs_trans_dqjoin`, `xfs_trans_log_dquot`) used by quota update paths.
- Integration role: shared ABI between quota core, quota syscalls, transaction accounting, and hook consumers; encapsulates the three per-type radix trees and default-limit state.
- Risks: helpers assume valid `xfs_dqtype_t`; invalid types fall into `ASSERT(0)` and return `NULL`, so misuse is a debug-time catch more than a runtime guard.
- Study notes: `qi_dqchunklen`, `qi_dqperchunk`, expiry bounds, and the hook lists explain what state `xfs_qm.c` computes and why later syscall/reporting code can avoid rereading defaults.
