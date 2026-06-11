# Research: sources/bpf-next/fs/fat/nfs.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/nfs.c`
- Purpose: FAT export/NFS support, including file handle encoding/decoding, parent reconstruction, and special no-stale read-only mode.
- Important symbols: `struct fat_fid` encodes inode and parent identity; `fat_dget()` looks up directory inodes by `i_logstart`; `fat_ilookup()`/`__fat_nfs_get_inode()` bridge file handles back to inodes; `fat_encode_fh_nostale()`, `fat_fh_to_*`, and `fat_get_parent()` implement export operations; `fat_rebuild_parent()` reconstructs disconnected parents from `..` and directory scans.
- Dependencies: depends on inode hash lookups (`fat_iget()`, `fat_build_inode()`), directory cluster lookup via `fat_get_dotdot_entry()`, and `fat_scan_logstart()` from `dir.c`.
- Integration role: wired into `fat_fill_super()` through `sb->s_export_op`, with alternate behavior when `nfs=nostale_ro` is enabled. It is the layer that turns FAT’s unstable directory layout into something NFS can re-find.
- Risks: inode identity is weaker than Unix filesystems because FAT lacks native inode numbers; no-stale mode depends on stable `i_pos` and read-only assumptions; parent rebuild is heuristic and directory corruption or duplicate linkage could break it.
- Study notes: `i_pos` is the crucial exported identity in nostale mode, while normal mode falls back to VFS inode numbering. This file makes the inode/directory hash tables in `inode.c` materially important.
