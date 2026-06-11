# Research: sources/bpf-next/fs/efs/inode.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/inode.c`
- Purpose: inode loading from disk, extent decoding/mapping, and regular-file/symlink address-space ops.
- Important symbols: `efs_iget()`, `extent_copy()`, `efs_map_block()`, `efs_extent_check()`, `efs_aops`, and `_efs_bmap()`.
- Dependencies/integration: reads raw EFS dinodes via `sb_bread()`, fills VFS inode metadata, and chooses ops by file type. Extent mapping supports both direct extents and indirect extent blocks.
- Risks: indirect extent search logic is intricate and uses cached `lastextent` for locality. Any corruption in extent metadata yields warnings and `0` block mapping rather than recovery. Unsupported inode modes fail hard.
- Study notes: `efs_iget()` computes on-disk inode position from cylinder-group geometry in `efs_sb_info`; `efs_map_block()` is the core algorithm to study for EFS extent layout.
