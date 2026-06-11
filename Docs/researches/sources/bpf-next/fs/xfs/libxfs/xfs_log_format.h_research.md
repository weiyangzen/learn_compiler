# Research: sources/bpf-next/fs/xfs/libxfs/xfs_log_format.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_log_format.h`
Purpose: master definition of XFS on-disk log and logged-item formats, plus related flags and helper macros.

Important symbols/configuration:
- Physical log layout: `xlog_rec_header`, `xlog_rec_ext_header`, `XLOG_*` sizing/version constants, `xlog_assign_lsn`.
- Transaction framing: `struct xfs_trans_header`, `XFS_TRANS_HEADER_MAGIC`, `XFS_TRANS_CHECKPOINT`.
- Log item type codes: `XFS_LI_*` for inode, buffer, dquot, deferred-intent items, realtime variants, attr items, exchange-mapping items.
- Inode logging ABI: `struct xfs_inode_log_format`, `_32` variant, `XFS_ILOG_*` field bits, `struct xfs_log_dinode`.
- Buffer logging ABI: `struct xfs_buf_log_format`, `XFS_BLF_*`, `enum xfs_blft`.
- Deferred op log formats: EFI/EFD, RUI/RUD, CUI/CUD, BUI/BUD, XMI/XMD, ATTRI/ATTRD.
- Quota/log-creation formats: `xfs_dq_logformat`, `xfs_qoff_logformat`, `xfs_icreate_log`.

Dependencies:
- Relies on stable struct sizes/offsets enforced by `xfs_ondisk.h`.
- Consumed by logging, recovery, reservation, and replay code.

Integration role:
- ABI boundary for journal contents and recovery parsing.
- Defines exactly what metadata updates can be replayed after crash.

Risks:
- Layout compatibility is extremely sensitive; comments call out 32-bit packing and i386 checksum quirks.
- Some flags (`XFS_ILOG_TIMESTAMP`, `XFS_ILOG_IVERSION`) are in-memory only and must not leak to disk.
- Host-endian `xfs_log_dinode` is intentional, which is unusual and recovery-sensitive.

Study notes:
- This is the reference file for any log item size, item type, or replay format question.
- The separation between on-disk dinode and logged incore dinode is deliberate and easy to miss.
