# Research: sources/bpf-next/fs/nilfs2/btnode.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/btnode.c`
- Purpose/integration: implements the page-cache side of NILFS B-tree node storage. It initializes the auxiliary node-cache inode, allocates/submits node buffers, deletes cached nodes, and supports moving a node from one cache key/block number to another during DAT/block-pointer updates.
- Key symbols/deps: `nilfs_init_btnc_inode()`, `nilfs_btnode_create_block()`, `nilfs_btnode_submit_block()`, `nilfs_btnode_delete()`, and the `prepare/commit/abort_change_key()` trio. Depends on `nilfs_grab_buffer()`, folio/xarray APIs, `nilfs_dat_translate()`, `nilfs_buffer_cache_aops`, and buffer-head state flags like `BH_NILFS_Node`.
- Risks/study notes: code relies on careful folio lock/ref discipline and uses internal sentinel errors like `-EEXIST`/`-EBUSY`. Key-change logic has two modes: full-folio move when `i_blkbits == PAGE_SHIFT`, otherwise copy-and-delete fallback. Duplicate-use detection reports corruption rather than recovering silently.
