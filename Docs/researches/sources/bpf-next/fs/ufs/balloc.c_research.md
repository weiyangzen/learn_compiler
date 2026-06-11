# Research: sources/bpf-next/fs/ufs/balloc.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/ufs/balloc.c`
- **Purpose:** Fragment/block allocation, free-space accounting, fragment growth, relocation of pagecache block numbers after reallocation, and cylinder-group bitmap scanning.
- **Key symbols:** `ufs_free_fragments()` / `ufs_free_blocks()` release storage and update cylinder-group/global counts; `ufs_new_fragments()` handles tail growth, fragment extension, or full-block move-and-copy; `ufs_add_fragments()`, `ufs_alloc_fragments()`, `ufs_alloccg_block()`, `ufs_bitmap_search()` implement the allocator; `ufs_change_blocknr()` retargets mapped buffers after block relocation.
- **Dependencies / integration:** Uses cylinder-group cache from `cylinder.c`, superblock private geometry/state, inode fragment metadata (`i_lastfrag`), and buffer-head based pagecache helpers. This is the core write-path storage allocator for UFS.
- **Risks / study notes:** Heavy mutable shared-state updates are serialized by `UFS_SB(sb)->s_lock`. Many integrity checks log/panic on bitmap inconsistencies. The allocator supports fragment granularity, which is the main conceptual difference from simpler block-only filesystems.
