# Research: sources/bpf-next/fs/affs/bitmap.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/bitmap.c`
Purpose: manages AFFS free-space bitmaps: count free blocks, allocate/free blocks, initialize bitmap state on mount, and release bitmap resources. Key symbols: `affs_count_free_blocks()`, `affs_free_block()`, `affs_alloc_block()`, `affs_init_bitmap()`, `affs_free_bitmap()`.
Dependencies: `affs_sb_info` bitmap fields, block IO wrappers, checksum conventions, delayed superblock dirtying, and mount read-only state. Integration role: allocator backend for file/data/metadata growth and `statfs`.
Risks: code mutates on-disk bitmap and checksum words directly; allocation includes same-word preallocation, so inode-local `i_pa_cnt/i_lastalloc` must stay consistent. Study notes: mount can be forced read-only if bitmap/root flag/checksum is invalid; last bitmap block is post-processed to mark unused trailing bits allocated.
