# Research: sources/bpf-next/fs/overlayfs/file.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/overlayfs/file.c`
- Purpose: overlayfs regular-file operations layer that opens backing files, forwards I/O to lower/upper real files, switches to upper after copy-up, and preserves overlay-visible metadata semantics.
- Important symbols: `ovl_open_realfile()`, `ovl_real_file_path()`, `ovl_real_file()`, `ovl_open()`, `ovl_read_iter()`, `ovl_write_iter()`, `ovl_splice_read()`, `ovl_splice_write()`, `ovl_fsync()`, `ovl_fallocate()`, `ovl_copyfile()`, `ovl_remap_file_range()`, `ovl_file_operations`.
- Dependencies/integration: depends on copy-up checks, realpath resolution, backing-file helpers, overlay credential switching, and inode attribute refresh in `inode.c`.
- Risks/study notes: `struct ovl_file` caches both original real file and lazily-opened upper file to survive later copy-up/metacopy transitions; writes/fallocate/remap update overlay attrs and often clear/set privileges on the real file first; fsync intentionally avoids syncing lower data in cases that could yield read-only errors.
