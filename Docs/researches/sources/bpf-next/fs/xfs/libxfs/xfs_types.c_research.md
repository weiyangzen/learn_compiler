# Research: sources/bpf-next/fs/xfs/libxfs/xfs_types.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_types.c`
Purpose: implements structural verifiers for filesystem/AG/RT block numbers, inode numbers, file offsets, and icount bounds.

Important symbols/configuration:
- Data-device checks: `xfs_verify_fsbno`, `xfs_verify_fsbext`.
- Inode checks: `xfs_verify_ino`, `xfs_verify_dir_ino`, `xfs_is_sb_inum`.
- RT checks: `xfs_verify_rtbno`, `xfs_verify_rtbext` now understand RT groups, per-group extent counts, and reserved RTSB space in group 0.
- Count/range helpers: `xfs_icount_range`, `xfs_verify_icount`, `xfs_verify_fileoff`, `xfs_verify_fileext`, `xfs_verify_dablk`.

Dependencies/integration:
- RT validation relies on `xfs_rtb_to_rgno`, `xfs_rtb_to_rtx`, and `xfs_rtgroup_extents`, tying low-level address verification to RT-group geometry.
- Directory inode validation excludes internal SB-managed inodes such as RT bitmap/summary and quota inodes.

Risks:
- `xfs_verify_rtbno` changes semantics significantly when RT groups are enabled; callers must not assume “rtbno < sb_rblocks” is sufficient.
- `xfs_icount_range` walks all per-AG structures; incorrect AG inode limits would distort validation.

Study notes:
- This file is a good checkpoint for understanding what XFS considers allocatable vs reserved address space.
- RTSB reservation is enforced here by rejecting `(rgno == 0 && rtx == 0)` when `xfs_has_rtsb`.
