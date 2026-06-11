# Research: sources/bpf-next/fs/udf/ialloc.c

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/ialloc.c`
- Handles inode allocation and freeing at the UDF level.
- `udf_new_inode()` allocates a fresh VFS inode, chooses FE vs EFE backing, allocates the on-disk block via `udf_new_block()`, initializes UDF-private fields, picks AD format from mount flags, and inserts the inode into the inode cache. `udf_free_inode()` releases the single FE/EFE block.
- Dependencies are allocator entry points, superblock flags (`UDF_FLAG_USE_EXTENDED_FE`, `UDF_FLAG_USE_AD_IN_ICB`, `UDF_FLAG_USE_SHORT_AD`), logical-volume unique IDs, and standard inode ownership/timestamp helpers.
- Integration role: used by create/mkdir/symlink and other object-creation paths elsewhere in UDF.
- Risks: if allocation succeeds but later insertion fails, cleanup relies on bad-inode/iput eviction flow rather than explicit rollback in this function; inode numbering is derived from mapped block location, so allocator correctness feeds identity.
- Study notes: directory location is used as the initial allocation goal, and `i_data` sizing differs between FE and EFE because the descriptor headers have different sizes.
