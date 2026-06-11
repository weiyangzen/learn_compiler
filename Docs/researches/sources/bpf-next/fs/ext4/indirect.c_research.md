# Research: sources/bpf-next/fs/ext4/indirect.c

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/indirect.c`
- Purpose: implements mapping, allocation, truncation, and hole-punching for non-extent ext4 inodes that still use direct/indirect/double-indirect/triple-indirect block pointers.
- Important symbols/configuration: `ext4_block_to_path`, `ext4_get_branch`, `ext4_ind_map_blocks`, `ext4_alloc_branch`, `ext4_splice_branch`, `ext4_ind_truncate`, `ext4_ind_remove_space`. The code assumes the inode is not extent-based and explicitly rejects bigalloc allocation for this path.
- Dependencies: JBD2 write-access/dirtying, block allocation helpers (`ext4_mb_new_blocks`, `ext4_new_meta_blocks`), truncate helpers, inode/block validity checks, and `i_data_sem` locking.
- Integration role: this is the legacy block-mapping backend used by `ext4_map_blocks()` when the inode does not carry `EXT4_INODE_EXTENTS`. It also supplies truncate and punch-hole logic for that legacy format.
- Risks: the code must maintain tree consistency across partial allocation, transaction restarts, and truncation races. Credit-restarter logic intentionally drops `i_data_sem`, so correctness depends on the surrounding truncation invariants. Any corruption in indirect blocks can cascade into block-freeing mistakes, hence the repeated validity checks.
- Study notes: the central flow is path decode -> branch lookup -> optional allocate/splice. Truncation/removal code is more intricate than mapping code because it must preserve partially shared branches while freeing everything beyond a logical cutoff.
