# Research: sources/bpf-next/fs/jfs/jfs_discard.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/jfs_discard.c`
- Purpose: discard/TRIM support for JFS. `jfs_issue_discard()` issues block discard requests, and `jfs_ioc_trim()` validates a `fstrim_range`, converts byte ranges to filesystem blocks, and trims free extents AG by AG via `dbDiscardAG()`.
- Dependencies/integration/risk: depends on block-layer discard helpers, superblock/block-size geometry, the bmap allocator, and `s_umount` for serialization. Study note: the trim path reports actual trimmed length back through `range->len`, and validity checks are based on AG size, map size, and minimum extent size.
