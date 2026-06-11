# Research: sources/bpf-next/fs/ufs/inode.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/ufs/inode.c`
- **Purpose:** UFS inode read/writeback, block/fragment mapping, buffered I/O hooks, truncate logic, and inode eviction.
- **Key symbols:** `ufs_block_to_path()` maps a logical block to direct/single/double/triple-indirect offsets; `ufs_frag_map()` follows the pointer chain with sequence-lock retry logic; `ufs_inode_getfrag()` / `ufs_inode_getblock()` allocate direct or indirect fragments; `ufs_getfrag_block()` is the `get_block_t` callback used by pagecache I/O; `ufs_iget()` reads on-disk UFS1/UFS2 inodes; `ufs_update_inode()` writes them back; `ufs_truncate_blocks()` frees direct and indirect branches; `ufs_setattr()` routes size changes through `ufs_truncate()`.
- **Dependencies / integration:** Central bridge between VFS and the rest of UFS: it ties together allocators from `balloc.c`, directory write helpers from `dir.c`, and on-disk format accessors/macros from `ufs_fs.h` / `util.h`.
- **Risks / study notes:** Concurrency around metadata pointers uses `meta_lock` sequence locks plus `truncate_mutex`; this is the main area to study for race safety. The code supports both UFS1 and UFS2 layouts, inline symlinks, and fragment-based direct-block extension, making it the densest implementation file in the UFS subset.
