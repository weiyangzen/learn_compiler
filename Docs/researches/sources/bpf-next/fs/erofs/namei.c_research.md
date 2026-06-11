# Research: sources/bpf-next/fs/erofs/namei.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/namei.c`
- Purpose: directory lookup for EROFS using block-level and in-block binary search.
- Important symbols: `erofs_dirnamecmp()`, `find_target_dirent()`, `erofs_find_target_block()`, `erofs_namei()`, `erofs_lookup()`, and `erofs_dir_iops`.
- Dependencies/integration: relies on sorted `struct erofs_dirent` arrays and metadata reads through `erofs_bread()`. Successful lookup returns an on-disk `nid`, then `erofs_iget()` instantiates the inode.
- Risks: correctness assumes directory entries are alphabetically sorted and `nameoff` offsets are sane. Corruption tends to surface as `-EFSCORRUPTED` after validation failures.
- Study notes: lookup is two-stage binary search: first choose the candidate block by comparing the first entry in each block, then binary-search within that block’s dirent table.
