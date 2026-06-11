# Research: sources/bpf-next/fs/nilfs2/ifile.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/ifile.c`
- Purpose/integration: manages the inode file (`ifile`), which stores on-disk inode records and their allocation state.
- Key symbols/deps: `nilfs_ifile_create_inode()`, `nilfs_ifile_delete_inode()`, `nilfs_ifile_get_inode_block()`, `nilfs_ifile_count_free_inodes()`, `nilfs_ifile_read()`. Depends on persistent allocator helpers (`nilfs_palloc_*`), MDT setup, and checkpoint import via `nilfs_cpfile_read_checkpoint()`.
- Risks/study notes: inode allocation/freeing updates allocator metadata and directly dirties the containing entry block. `nilfs_ifile_read()` binds a root/checkpoint to its ifile contents, so inode lookup semantics depend on the root object passed in.
