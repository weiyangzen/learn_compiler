# Research: sources/bpf-next/fs/freevxfs/vxfs_inode.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_inode.c`
- Purpose: decodes on-disk VxFS inodes into VFS inodes, supports multiple lookup paths for metadata inodes, and finalizes per-type VFS operations.
- Important symbols: `vxfs_transmod()`, `dip2vip_cpy()`, `vxfs_blkiget()`, `__vxfs_iget()`, `vxfs_stiget()`, `vxfs_iget()`, `vxfs_evict_inode()`.
- Dependencies/integration: depends on superblock bootstrap state (`vsi_ilist`, `vsi_stilist`), pagecache or buffer-cache reads, directory ops from `vxfs_lookup.c`, read aops from `vxfs_subr.c`/`vxfs_immed.c`, and VFS helpers for symlinks/special files.
- Risks: read path is split between buffer-cache bootstrap and pagecache steady state; symlink handling differs for immediate vs non-immediate data; type/org mismatches would surface late via mode conversion or block mapping warnings.
- Study notes: `dip2vip_cpy()` is the core on-disk decode routine; it endian-swaps fixed fields but intentionally memcpy’s the organization union raw because its interpretation depends on `vii_orgtype`.
