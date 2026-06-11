# Research: sources/bpf-next/fs/xfs/libxfs/xfs_format.h

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_format.h`
- Purpose: central XFS on-disk format contract. It defines superblocks, AG headers, inodes, quota/symlink/ACL layouts, btree block headers, record formats, feature bits, timestamp encoding, and geometry conversion macros. This is ABI-critical kernel/userspace/shared metadata description code.
- Important symbols/configuration: `xfs_sb` / `xfs_dsb`, v1-v5 superblock version bits, `sb_features_{compat,ro_compat,incompat,log_incompat}`, AG headers (`xfs_agf`, `xfs_agi`, `xfs_agfl`), `xfs_dinode`, inode flags (`XFS_DIFLAG*`, `XFS_DIFLAG2*`), btree magics (`XFS_IBT_*`, `XFS_BMAP_*`, `XFS_REFC_*`, etc.), large timestamp helpers (`xfs_unix_to_bigtime`, `xfs_bigtime_to_unix`), quota bigtime helpers, and dense conversion macros such as `XFS_FSB_TO_BB`, `XFS_AGB_TO_FSB`, `XFS_INO_TO_AGNO`.
- Dependencies: relies on XFS integer typedefs and endian types defined elsewhere; many macros assume `struct xfs_mount` fields like `m_sb`, `m_blkbb_log`, `m_groups`, and feature helpers such as `xfs_has_crc`, `xfs_has_v3inodes`.
- Integration role: every allocator, verifier, scrubber, bulkstat/ioctl path, and repair tool must agree with these layouts. `xfs_ialloc*` and `xfs_ialloc_btree*` directly consume `xfs_agi`, `xfs_inobt_rec`, inode geometry constants, and inode/AG addressing macros from here.
- Risks: field contiguity and padding are explicitly part of correctness (`sb_*` counters, `secondary_sb_whack` note, `xfs_trans_apply_sb_deltas()` note). Endianness is mixed (`__be*` with CRC fields often `__le32`). Feature mismatches like `sb_bad_features2` are compatibility landmines. One macro appears suspicious: `XFS_RMAP_IS_UNWRITTEN(len)` tests `off`, not `len`.
- Study notes: read this as the canonical wire-format layer first. Track differences between incore and ondisk structs, especially v5/CRC additions, sparse inode support, realtime groups, bigtime, and large extent count support.
