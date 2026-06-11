# Research: sources/bpf-next/fs/hfsplus/attributes.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/attributes.c`
- Purpose: HFS+ attributes-tree record management for inline extended attributes.
- Important symbols: cache lifecycle via `hfsplus_create_attr_tree_cache()`; comparator/key builder `hfsplus_attr_bin_cmp_key()` / `hfsplus_attr_build_key()`; CRUD helpers `hfsplus_find_attr()`, `hfsplus_create_attr()`, `hfsplus_delete_attr()`, `hfsplus_replace_attr()`, and `hfsplus_delete_all_attrs()`.
- Dependencies/integration: uses the generic HFS+ B-tree search/mutation layer with attributes-specific search strategies, and marks both the attr-tree inode and target inode dirty after updates. Only inline-data records are actually supported; fork/extents attribute record types are recognized but not implemented.
- Risks/study notes: `hfsplus_attr_build_record()` hard-rejects values above `HFSPLUS_MAX_INLINE_DATA_SIZE`; callers should expect `-E2BIG`, not automatic spill to fork/extents form. Delete paths reread and preserve the search key before removal to avoid B-tree corruption during parent-key updates.
