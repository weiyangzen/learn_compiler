# Research: sources/bpf-next/fs/gfs2/export.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/export.c`
- Purpose: implements exportfs/NFS filehandle encoding and decode helpers for GFS2.
- Important symbols/config: `gfs2_encode_fh`, `gfs2_fh_to_dentry`, `gfs2_fh_to_parent`, `gfs2_get_name`, `gfs2_get_parent`, `gfs2_export_ops`; supported fh sizes are `GFS2_SMALL_FH_SIZE`, `GFS2_LARGE_FH_SIZE`, `GFS2_OLD_FH_SIZE`.
- Dependencies/integration: uses GFS2 inum pairs (`no_formal_ino`, `no_addr`), directory scanning via `gfs2_dir_read`, glocks for safe parent-name lookup, and `gfs2_lookup_by_inum` for fh resolution.
- Risks: decode rejects missing formal inode values as stale. `gfs2_get_name` performs a full directory read to reverse-map child name from parent, so correctness depends on directory iteration and glock coverage.
- Study notes: filehandles encode both formal inode number and disk address, with optional parent identity for reconnecting parent relationships.
