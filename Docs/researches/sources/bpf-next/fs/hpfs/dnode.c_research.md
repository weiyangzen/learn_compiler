# Research: sources/bpf-next/fs/hpfs/dnode.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/dnode.c`
- Purpose: manage HPFS directory B-tree nodes: inserting/removing dirents, splitting/merging dnodes, path-position maintenance, and traversal helpers.
- Important symbols: `hpfs_add_pos/del_pos()`, `hpfs_add_de()`, `hpfs_add_dirent()`, `hpfs_remove_dirent()`, `hpfs_count_dnodes()`, `hpfs_de_as_down_as_possible()`, `map_pos_dirent()`, `map_dirent()`, `hpfs_remove_dtree()`, `map_fnode_dirent()`.
- Dependencies: dnode/fnode mapping, dnode allocation/freeing, name comparison, and global inode-specific read-dir position bookkeeping stored in `hpfs_inode_info::i_rddir_off`.
- Integration role: this is the core directory mutation engine used by create, rename, unlink, rmdir, and readdir state repair.
- Risks/study notes: code maintains live `loff_t *` readers’ positions during structural modifications, which is unusual and fragile. Many balancing paths allocate memory mid-operation; comments explicitly note corruption risk if splitting cannot complete.
