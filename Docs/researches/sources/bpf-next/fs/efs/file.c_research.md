# Research: sources/bpf-next/fs/efs/file.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/file.c`
- Purpose: block mapping helpers for read-only regular-file access.
- Important symbols: `efs_get_block()` and `efs_bmap()`.
- Dependencies/integration: `efs_get_block()` is used by generic buffer-head/block helpers (`block_read_full_folio`, `generic_block_bmap`). Actual logical-to-physical resolution is delegated to `efs_map_block()`.
- Risks: code is read-only and returns `-EROFS` on `create`; range checks depend on `inode->i_blocks`. Under `DEBUG`, warning code references `block` inside `efs_get_block()` although the parameter is `iblock`, suggesting stale debug-only code.
- Study notes: very thin layer; most real complexity is in `inode.c` extent walking.
