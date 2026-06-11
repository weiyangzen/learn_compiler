# Research: sources/bpf-next/fs/omfs/dir.c

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/omfs/dir.c`
- Purpose: OMFS directory hashing, lookup, insertion, deletion, rename, and iteration.
- Important symbols: `omfs_hash` computes a case-folded bucket hash; `omfs_get_bucket` and `omfs_scan_list` implement bucket-head plus linked-list lookup; `omfs_add_link`/`omfs_delete_entry` mutate directory chains; `omfs_readdir` encodes traversal state in `ctx->pos`.
- Data model: a directory is one inode block with a bucket table starting at `OMFS_DIR_START`; each bucket points to a linked list of inode blocks via `i_sibling`.
- Dependencies: relies on `omfs_bread`, `omfs_iget`, `omfs_new_inode`, `omfs_make_empty`, and `omfs_is_bad`, plus VFS directory helpers like `dir_emit` and `d_splice_alias`.
- Integration role: maps OMFS’s name-based hash chains into standard inode/file operations (`omfs_dir_inops`, `omfs_dir_operations`).
- Risks: `omfs_dir_is_empty()` returns `*ptr != ~0` after the loop, which can dereference past the bucket array if the directory is actually empty; `strncmp(oi->i_name, name, namelen)` does not verify stored-name length beyond the lookup length; delete/add operations are not journaled and depend on dirty-buffer writeback ordering.
- Study notes: readdir position is nonstandard but deliberate: high 12 bits store bucket index + 1, low 20 bits store list position within a bucket. That encoding is central to resumable directory iteration.
