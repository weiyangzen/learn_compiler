# Research: sources/bpf-next/fs/nilfs2/inode.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/inode.c`
- Purpose/integration: central inode lifecycle and address-space glue: block mapping, folio IO, writeback, inode creation/loading/eviction, truncation, dirty tracking, permission checks, fiemap, and attachment of B-tree node-cache/shadow/GC helper inodes.
- Key symbols/deps: `nilfs_get_block()`, `nilfs_aops`, `nilfs_new_inode()`, `nilfs_iget*()` family, `nilfs_attach_btree_node_cache()`, `nilfs_write_inode_common()`, `nilfs_truncate()`, `nilfs_evict_inode()`, `nilfs_dirty_inode()`, `nilfs_fiemap()`. Depends on bmap lookup/insert/truncate, DAT lock coverage, ifile/cpfile/MDT services, transaction APIs, and root object accounting.
- Risks/study notes: this is the main integration hub. Important subtleties are checkpoint-root aware permissions, extra inodes for btnode/shadow/GC roles, and mixed VFS/NILFS dirty-state handling (`NILFS_I_DIRTY`, busy/queued lists, metadata file exceptions). Truncation/eviction intentionally ignore some failures after logging warnings.
