# Research: sources/bpf-next/fs/hpfs/inode.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/inode.c`
- Purpose: inode initialization, disk-to-inode population, inode writeback, setattr handling, and eviction.
- Important symbols: `hpfs_init_inode()`, `hpfs_read_inode()`, `hpfs_write_inode_ea()`, `hpfs_write_inode()`, `hpfs_write_inode_nolock()`, `hpfs_setattr()`, `hpfs_write_if_changed()`, `hpfs_evict_inode()`.
- Dependencies: fnode/directory mapping, EA access helpers, file/directory ops exported from other HPFS units, and mount options stored in `hpfs_sb_info`.
- Integration role: translates HPFS fnode plus EA metadata into VFS inode state and pushes VFS state back into dirent/fnode fields.
- Risks/study notes: UID/GID/MODE and symlink data are encoded as EAs, not only as native inode fields. Writeback finds the parent directory inode and updates matching dirents, so parent linkage integrity is crucial. Root inode handling is special-cased repeatedly.
