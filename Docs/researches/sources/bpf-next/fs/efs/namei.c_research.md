# Research: sources/bpf-next/fs/efs/namei.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/namei.c`
- Purpose: directory lookup and exportfs/NFS filehandle support.
- Important symbols: `efs_find_entry()`, `efs_lookup()`, `efs_nfs_get_inode()`, `efs_fh_to_dentry()`, `efs_fh_to_parent()`, and `efs_get_parent()`.
- Dependencies/integration: directory search reuses EFS directory block parsing logic and then calls `efs_iget()` for inode instantiation.
- Risks: lookup is linear over directory blocks and slots. `efs_get_parent()` finds `..` by directory scan rather than dedicated metadata.
- Study notes: export support is generic: EFS supplies an inode resolver and hands off to `generic_fh_to_*`.
