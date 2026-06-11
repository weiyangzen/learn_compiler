# Research: sources/bpf-next/fs/ufs/ufs_fs.h

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/ufs/ufs_fs.h`
Purpose: UFS on-disk ABI header: constants, macros, directory/inode/superblock/cylinder-group structs, and cached private-info structs.

Important symbols/configuration:
- On-disk constants and search offsets:
  - `UFS_MAGIC`, `UFS2_MAGIC`, HP-specific magic values
  - `SBLOCK_*`, `SBLOCKSEARCH`
  - `UFS_ROOTINO`, `UFS_MAXNAMLEN`, `UFS_LINK_MAX`
- Format/encoding flags packed into `ufs_sb_info.s_flags`:
  - directory entry encoding (`UFS_DE_*`)
  - uid encoding (`UFS_UID_*`)
  - superblock state encoding (`UFS_ST_*`)
  - cylinder-group encoding (`UFS_CG_*`)
  - fs type (`UFS_TYPE_UFS1/UFS_TYPE_UFS2`)
- Disk-layout structs:
  - `ufs_dir_entry`
  - `ufs_csum`, `ufs2_csum_total`, `ufs_csum_core`
  - `ufs_cylinder_group`, `ufs_old_cylinder_group`
  - `ufs_inode`, `ufs2_inode`
  - split superblock views: `ufs_super_block_first/second/third`
- In-memory cached geometry:
  - `struct ufs_cg_private_info`
  - `struct ufs_sb_private_info`
- Many address/geometry macros depend on a local `uspi` variable (`ufs_cgstart`, `ufs_inotofsba`, `ufs_blkoff`, etc.).

Dependencies:
- Uses `__fs16/__fs32/__fs64` bitwise types and `div64` helpers.
- Consumed by all UFS implementation files.

Integration role:
- This file defines the ABI boundary to disk and the cached derived geometry used at runtime.

Risks:
- Macro-heavy API assumes caller-local identifiers like `uspi` and sometimes `sb`; misuse is easy.
- Split superblock structs encode disk layout very literally; packing/alignment assumptions matter.
- UFS1/UFS2 and vendor-flavour overlays share fields at different offsets, so wrong flavour/endianness interpretation is dangerous.

Study notes:
- Treat `ufs_sb_private_info` as the normalized runtime view of the raw superblock.
- The split `first/second/third` superblock structs explain why `super.c` reads multi-fragment superblocks and accesses fields through helpers.
