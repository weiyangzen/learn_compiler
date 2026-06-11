# Research: sources/bpf-next/fs/ntfs/object_id.c

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/object_id.c`
Purpose: `$Extend/$ObjId` index maintenance for removing object ID index entries when an inode loses its object ID.

Important symbols:
- Local packed structs: `object_id_index_key`, `object_id_index_data`, `object_id_index`.
- `open_object_id_index()` resolves `$Extend/$ObjId` and opens its index context using `objid_index_name`.
- `remove_object_id_index()` reads the object ID attribute payload and removes the matching index entry.
- `ntfs_delete_object_id_index()` is the exported entry point used by delete paths.

Dependencies:
- Uses directory lookup via `ntfs_lookup_inode_by_name()`, `ntfs_iget()`, index context APIs, and attribute inode access with `ntfs_attr_iget()`/`ntfs_inode_attr_pread()`.

Integration role:
- Called from deletion paths in `namei.c` to keep `$ObjId` index synchronized with attribute removal / inode teardown.

Risks:
- `remove_object_id_index()` returns `-ENODATA` for short reads or zero `data_size`; callers need to decide whether that is fatal or equivalent to “nothing to do”.
- `open_object_id_index()` returns `NULL` on many failures without distinguishing cause.

Study notes:
- The file only covers deletion/unindexing, not creation/update of object IDs.
- Index dirtiness is explicit: `ntfs_index_entry_mark_dirty(xo)` and `mark_mft_record_dirty(xoni)`.
