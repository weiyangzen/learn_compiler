# Research: sources/bpf-next/fs/ntfs/index.c

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/index.c`
- Purpose: NTFS B-tree index core: context management, lookup, iteration, insertion, deletion, index-block I/O, `$INDEX_ALLOCATION`/`$BITMAP` management, and root-to-large-index growth.
- Important symbols: `ntfs_index_entry_inconsistent()`, `ntfs_index_ctx_get/put/reinit()`, `ntfs_index_lookup()`, `ntfs_index_add_filename()`, `ntfs_ie_add()`, `ntfs_index_rm()/ntfs_index_remove()`, `ntfs_index_walk_down()`, `ntfs_index_next()`, plus many internal helpers for entry/block manipulation (`ntfs_ie_*`, `ntfs_ib_*`, `ntfs_ir_*`, `ntfs_ibm_*`).
- Dependencies: collation (`ntfs_collate`, filename collation rule constants), attribute lookup/update, MST fixup helpers, index inode opening via `ntfs_index_iget`, bitmap/index-allocation attributes, and MFT dirty tracking.
- Integration role: used by directory lookup/readdir and by inode metadata updates that must rewrite filename entries in directory indexes. It is the structural layer that turns NTFS on-disk indexes into mutable B-tree operations.
- Risks: mutation paths are complex and stateful, with retry-driven control flow (`-EAGAIN`) after splits or root reparenting; callers must relookup after structural changes. Consistency depends on synchronized updates across `$INDEX_ROOT`, `$INDEX_ALLOCATION`, and `$BITMAP`. Iteration helpers like `ntfs_index_walk_down()` do not visibly enforce the `MAX_PARENT_VCN` depth guard used elsewhere, so deep-tree traversal deserves scrutiny.
- Study notes: the main mental model is “lookup returns either exact entry or insertion point.” For growth: small root index can be reparented into a first index block, then later split blocks bubble a median upward. For removal: leaf deletion may recurse upward and can convert a large index back into a root-only leaf.
