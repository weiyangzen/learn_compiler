# Research: sources/bpf-next/fs/xfs/xfs_dir2_readdir.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_dir2_readdir.c`
- Purpose: implements `readdir` across XFS directory formats: shortform, block, leaf, and node.
- Important symbols: `xfs_dir3_get_dtype`, `xfs_dir2_sf_getdents`, `xfs_dir2_block_getdents`, `xfs_dir2_leaf_readbuf`, `xfs_dir2_leaf_getdents`, `xfs_readdir`.
- Dependencies/configuration: depends on directory geometry (`m_dir_geo`), data/block readers, extent mapping, Linux `dir_context`/`dir_emit`, and filetype support via `xfs_has_ftype`.
- Integration role: format-specific readers all normalize position handling through XFS dataptr/byte/db conversions and perform name validation before emitting entries. Leaf/node formats share the data-block walker plus readahead.
- Risks: offset translation is intricate and uses the `0x7fffffff` mask throughout. Corrupt names mark directory state sick and return `-EFSCORRUPTED`. Lock dropping/reacquiring around buffer reads and readahead means position/extent logic must stay consistent.
