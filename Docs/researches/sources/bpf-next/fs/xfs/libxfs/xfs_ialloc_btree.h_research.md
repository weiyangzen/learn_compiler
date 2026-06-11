# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ialloc_btree.h

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ialloc_btree.h`
- Purpose: public declarations/macros for inode btree layout and helpers.
- Important symbols/configuration: `XFS_INOBT_BLOCK_LEN(mp)` chooses CRC/non-CRC header size; address macros `XFS_INOBT_REC_ADDR`, `XFS_INOBT_KEY_ADDR`, `XFS_INOBT_PTR_ADDR`; cursor constructors; `xfs_inobt_maxrecs`; sparse conversion helper `xfs_inobt_irec_to_allocmask`; debug-only `xfs_inobt_rec_check_count`; reserve/size helpers; staged-btree commit; ondisk maxlevel query; cursor-cache lifecycle.
- Dependencies: tightly coupled to `xfs_format.h` record/key/pointer structs and generic btree header sizing macros.
- Integration role: shared contract between inode allocation logic and the generic btree implementation; the address macros are also explicitly noted as used in userspace.
- Risks: header-size selection via `xfs_has_crc` is layout-critical. The address macros assume exact packed layout and 1-based index conventions common in XFS btree code; misuse yields silent pointer math errors.
- Study notes: this header is the compact summary of the inode btree ABI. Read it after `xfs_format.h` and before `xfs_ialloc_btree.c` to anchor the block/record geometry.
