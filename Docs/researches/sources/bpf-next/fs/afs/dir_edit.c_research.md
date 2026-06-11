# Research: sources/bpf-next/fs/afs/dir_edit.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/dir_edit.c`
- **Purpose:** Performs local in-memory edits of cached directory blobs after successful server-side operations, avoiding full directory re-downloads for add/remove/update cases.
- **Key symbols:** Bitmap helpers `afs_find_contig_bits()`, `afs_set_contig_bits()`, `afs_clear_contig_bits()`, block accessor `afs_dir_get_block()`, and mutators `afs_edit_dir_add()`, `afs_edit_dir_remove()`, `afs_edit_dir_update()`, `afs_mkdir_init_dir()`.
- **Dependencies/integration:** Depends on the on-disk/XDR directory layout from `xdr_fs.h`, the iterator/search helpers from `dir_search.c`, inode size helpers and dirtying via netfs/fscache, and is invoked from `dir.c`/`dir_silly.c` `edit_dir` operation hooks.
- **Risks/study notes:** This code must keep three structures consistent at once: slot bitmap, allocation counters, and directory hash chains. Any size mismatch, callback invalidation, missing dirent, or hash inconsistency forces `afs_invalidate_dir()`. Study it together with `afs_dir_search_bucket()` because add/remove must preserve exactly what hashed lookup expects.
