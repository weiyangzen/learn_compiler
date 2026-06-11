# Research: sources/bpf-next/fs/udf/inode.c

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/inode.c`
- Core UDF inode implementation: reads/writes FE/EFE metadata, manages extent trees and caches, supplies address-space ops, handles inline-file (`AD_IN_ICB`) behavior, and implements block mapping, truncate, and file growth.
- Major symbols are `udf_aops`, `__udf_iget()`, `udf_read_inode()`, `udf_update_inode()`, `udf_get_block()`, `inode_bmap()`, `udf_extend_file()`, `udf_expand_file_adinicb()`, and the extent-manipulation helpers (`udf_next_aext`, `udf_write_aext`, `udf_add_aext`, `udf_delete_aext`, `udf_insert_aext`).
- Dependencies are broad: ECMA-167 structs, metadata-buffer management, block I/O helpers, the allocator from `balloc.c`, directory helpers, CRC/tag update helpers, and VFS page-cache / mpage infrastructure.
- Integration role: this file is the storage engine for nearly all higher-level UDF operations. Directory, regular-file, truncate, sync, and mount/iget paths all depend on it.
- Risks: this is the highest-complexity file in the set. Extent mutation is stateful and partially manual; the code explicitly notes that failed insertions can leak blocks or corrupt extent lists. Corrupt-media containment relies on caps like `UDF_MAX_ICB_NESTING` and `UDF_MAX_INDIR_EXTS`.
- Study notes: `AD_IN_ICB` is a separate storage mode with dedicated read/write/readahead/writeback paths. The extent cache stores a `bh`-backed `extent_position` for the last resolved logical range, so BH lifetime and cache invalidation (`udf_clear_extent_cache`) are essential to understand.
