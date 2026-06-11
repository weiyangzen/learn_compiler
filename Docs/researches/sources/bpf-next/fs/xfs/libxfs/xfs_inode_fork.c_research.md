# Research: sources/bpf-next/fs/xfs/libxfs/xfs_inode_fork.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_inode_fork.c`
Purpose: manages in-core inode fork contents for local data, extent arrays/tree state, btree roots, flush formatting, and COW fork setup.

Important symbols/configuration:
- `xfs_init_local_fork`, `xfs_iformat_local`: load inline/local fork data; symlink data gets a NUL terminator in memory.
- `xfs_iformat_extents`: converts embedded ondisk extent records into the in-core iext tree via `xfs_iext_insert`.
- `xfs_iformat_btree`: loads ondisk bmap root into `if_broot`; leaves extent records unread until later.
- `xfs_iformat_data_fork`, `xfs_iformat_attr_fork`: dispatch by inode mode / fork format.
- `xfs_broot_alloc`, `xfs_broot_realloc`, `xfs_idata_realloc`, `xfs_idestroy_fork`: fork memory lifecycle.
- `xfs_iextents_copy`: serializes in-core extents back to ondisk bmbt records.
- `xfs_iflush_fork`: writes current fork representation into a dinode according to format and log flags.
- `xfs_iext_state_to_fork`, `xfs_ifork_init_cow`, `xfs_iext_count_extend`, `xfs_ifork_is_realtime`.

Dependencies:
- Couples inode forks to bmap/btree code, iext tree, shortform dir/attr validators, remote symlink verifier, metadir-specific btrees, transaction logging, and tracepoints.

Integration role:
- Central loader/flusher for fork state during inode instantiation and inode logging/writeback.
- Bridges on-disk fork formats and the in-core extent tree/broot structures used by allocation/mapping code.

Risks:
- `if_needextents` uses release semantics; correctness depends on paired acquire loads elsewhere.
- Format-specific cleanup is nonuniform; callers must use `xfs_ifork_zap_attr` / `xfs_idestroy_fork` correctly on failure.
- `xfs_iextents_copy` skips delayed-allocation/nullstart extents, so callers must size buffers from physical extents only.

Study notes:
- The file’s main split is local vs extents vs btree vs metadata-btree.
- For btree-format forks, in-core extent tree stays empty until separate extent-read logic runs.
