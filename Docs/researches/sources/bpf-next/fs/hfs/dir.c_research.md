# Research: sources/bpf-next/fs/hfs/dir.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/dir.c`
- Purpose: VFS directory operations for classic HFS.
- Important symbols: `hfs_lookup()` resolves a name through the catalog tree; `hfs_readdir()` emits `.`, `..`, then iterates catalog records under the directory CNID; `hfs_create()/mkdir()/remove()/rename()` bridge VFS mutations to catalog operations.
- Dependencies/integration: uses `hfs_cat_build_key()`, `hfs_brec_read()/goto()`, `hfs_iget()`, and `struct hfs_readdir_data` to keep a stable readdir cursor across concurrent deletions. Exported `hfs_dir_operations` and `hfs_dir_inode_operations` attach this logic to directory inodes.
- Risks/study notes: `i_size` is treated as logical entry count, with positions `0` and `1` reserved for synthetic `.`/`..`; catalog corruption can break that assumption. Readdir validates record sizes/types before emitting, which is important because it reads variable-sized on-disk catalog entries directly.
