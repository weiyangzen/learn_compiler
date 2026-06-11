# Research: sources/bpf-next/fs/xfs/scrub/readdir.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/readdir.c`
- Purpose: shared directory traversal and lookup helpers for scrub/repair, handling all XFS directory formats plus lock-acquisition support for parent-pointer validation.
- Important symbols: `xchk_dir_walk_sf`, `xchk_dir_walk_block`, `xchk_dir_walk_leaf`, `xchk_dir_walk`, `xchk_dir_lookup`, `xchk_dir_trylock_for_pptrs`.
- Dependencies/integration: wraps XFS dir format readers (`xfs_dir3_block_read`, `xfs_dir3_data_read`, `xfs_dir_lookup_args`, `xfs_dir2_format`) and is used heavily by nlink, parent, and repair code. `xchk_dir_trylock_for_pptrs` coordinates dual-inode trylocking for link cross-checks under scrub transaction constraints.
- Risks/study notes: callers must already hold directory ILOCK for walk/lookup. The tempfile-owner special case in `xchk_dir_lookup` is easy to miss: temporary directories are written with `sc->ip` as owner, so lookup owner must be overridden.
