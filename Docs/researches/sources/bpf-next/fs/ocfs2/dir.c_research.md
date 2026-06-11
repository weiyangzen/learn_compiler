# Research: sources/bpf-next/fs/ocfs2/dir.c

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dir.c`
Large directory implementation covering lookup, validation, readdir, insertion/deletion, inline-data directories, extent-backed directories, trailers, and indexed-directory (`dx`) creation/growth/rebalancing/truncation. Important symbols include `ocfs2_find_entry()`, `ocfs2_prepare_dir_for_insert()`, `__ocfs2_add_entry()`, `ocfs2_delete_entry()`, `ocfs2_readdir()`, `ocfs2_fill_new_dir()`, `ocfs2_extend_dir()`, and many `dx` helpers (`ocfs2_dx_dir_lookup`, rebalance, free-list maintenance, inline-root expansion). Dependencies span journaling, quota, extent allocation, metadata ECC, inode versioning, and directory-index on-disk formats. Main risks are corruption-sensitive dirent walking, many format variants gated by feature bits (`INLINE_DATA`, `INDEXED_DIR`, trailer/metaecc support), complicated transactional ordering during inline-to-extent or dx growth, and split/rebalance logic keyed by hash values; study the separation between unindexed data blocks and dx index blocks, plus trailer/free-list invariants.
