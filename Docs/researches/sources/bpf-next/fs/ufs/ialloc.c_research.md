# Research: sources/bpf-next/fs/ufs/ialloc.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/ufs/ialloc.c`
- **Purpose:** UFS inode allocation and free logic, including UFS2 lazy inode-chunk initialization.
- **Key symbols:** `ufs_free_inode()` clears the inode bitmap and updates counters; `ufs2_init_inodes_chunk()` zeroes newly initialized inode blocks on UFS2; `ufs_new_inode()` chooses a cylinder group, allocates an inode bit, initializes VFS/UFS inode state, inserts it into the inode hash, and writes UFS2 birthtime fields.
- **Dependencies / integration:** Uses cylinder-group loading from `cylinder.c`, on-disk count updates in superblock/cylinder metadata, and later relies on `inode.c` to persist full inode contents.
- **Risks / study notes:** Allocation policy is simplified compared with classic BSD descriptions: start in the parent’s CG, then quadratic rehash, then linear scan. It treats deleted directories as non-creatable parents and uses `insert_inode_locked()` before exposing the inode.
