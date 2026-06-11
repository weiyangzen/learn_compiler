# Research: sources/bpf-next/fs/xfs/xfs_refcount_item.h

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_refcount_item.h`
- Purpose: declarations and structure layouts for refcount intent/done log items.
- Important symbols: `XFS_CUI_MAX_FAST_EXTENTS`, `struct xfs_cui_log_item`, `xfs_cui_log_item_sizeof`, `struct xfs_cud_log_item`, `xfs_refcount_defer_add`, `xfs_cui_log_space`, `xfs_cud_log_space`.
- Dependencies: expects log-format structs and `struct xfs_log_item` from included XFS headers; consumed by reflink/refcount code and log recovery code.
- Integration role: the header defines the binary/in-core shape of CUI/CUD items and the fast-vs-dynamic allocation threshold.
- Risks: format sizing is part of log ABI; changes here would affect logging and recovery compatibility.
- Study notes: pair with `xfs_refcount_item.c`; the header alone shows the two-item protocol and the “fast extents” cutoff.
