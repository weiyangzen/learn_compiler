# Research: sources/bpf-next/fs/ufs/cylinder.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/ufs/cylinder.c`
- **Purpose:** Read, cache, and LRU-manage UFS cylinder group metadata blocks.
- **Key symbols:** `ufs_read_cylinder()` populates a `ufs_cg_private_info` plus its backing buffer-head array; `ufs_put_cylinder()` flushes rotor fields back and drops cached buffers; `ufs_load_cylinder()` implements cache lookup / promotion / replacement.
- **Dependencies / integration:** Called by block and inode allocators (`balloc.c`, `ialloc.c`) whenever per-cylinder-group bitmaps or counters are needed.
- **Risks / study notes:** Cache policy changes depending on whether total cylinder groups exceed `UFS_MAX_GROUP_LOADED`. Errors here propagate widely because almost every allocator path depends on a valid `ufs_cg_private_info`.
