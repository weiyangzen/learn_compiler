# Research: sources/bpf-next/fs/efs/symlink.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/symlink.c`
- Purpose: folio read op for EFS symlinks.
- Important symbols: `efs_symlink_read_folio()` and `efs_symlink_aops`.
- Dependencies/integration: reads up to two 512-byte blocks via `efs_bmap()` and copies the target into the folio buffer, then NUL-terminates it.
- Risks: symlink length above `2 * EFS_BLOCKSIZE` is rejected with `-ENAMETOOLONG`; only this small/medium symlink encoding is supported here.
- Study notes: unlike fast symlinks, target data always comes from data blocks in this implementation.
