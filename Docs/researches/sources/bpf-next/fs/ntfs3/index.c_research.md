# Research: sources/bpf-next/fs/ntfs3/index.c

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/index.c`
- Purpose: generic NTFS B-tree/index engine used for directory indexes (`$I30`) and special indexes (`$SII`, `$SDH`, `$O`, `$Q`, `$R`), covering comparison, search, insert, delete, split/merge, bitmap management, and index-allocation buffer I/O.
- Important symbols/config: `s_index_names[INDEX_MUTEX_TOTAL]` maps index mutex class to stream name; comparison dispatch comes from `get_cmp_func()` using `INDEX_ROOT.type` and `rule`; `cmp_fnames()`, `cmp_uint()`, `cmp_sdh()`, and `cmp_uints()` define collation semantics for each index family.
- Core data structures: `struct ntfs_fnd` is the search path/cache used across find/insert/delete; `struct indx_node` represents an index allocation buffer in memory; `struct bmp_buf` abstracts resident/nonresident index bitmap access.
- Search/read path: `indx_init()` validates root geometry; `indx_get_root()` fetches the resident root; `indx_read_ra()` reads and fixup-validates allocation buffers through `ntfs_read_bh_ra()`; `indx_find()`, `indx_find_sort()`, and `indx_find_raw()` provide keyed lookup, sorted traversal, and raw enumeration.
- Mutation path: `indx_insert_entry()` chooses root vs buffer insertion; `indx_insert_into_root()` can convert a pure-root tree into root+allocation+bitmap form; `indx_insert_into_buffer()` splits full allocation buffers and promotes separator entries upward; `indx_delete_entry()` handles leaf deletion, replacement from descendants, subtree cleanup, and full collapse back to an empty resident root.
- Allocation/bitmap integration: `indx_create_allocate()`, `indx_add_allocate()`, `indx_find_free()`, `indx_mark_used()`, `indx_mark_free()`, `indx_used_bit()`, `indx_shrink()`, and `indx_free_children()` tie index B-tree shape to separate NTFS bitmap/allocation attributes and call back into cluster allocation via attribute helpers.
- Risks: correctness depends on delicate invariants between on-disk entry sizes/flags and in-memory search stacks; many error paths must restore partially modified roots/buffers/bitmaps; recursion in `indx_insert_into_buffer()` and `indx_find_buffer()` is shallow in practice but still complicates corruption handling.
- Study notes: pair this with `namei.c` and `fsntfs.c` to see actual users; `hdr_find_e()`, `hdr_insert_de()`, and `hdr_delete_de()` are the local primitives most higher-level behavior builds on.
