# Research: sources/bpf-next/fs/xfs/xfs_dquot_item.h

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_dquot_item.h`
- Purpose: declares the in-core dquot log item.
- Important symbols: `struct xfs_dq_logitem` contains the generic log item, owning dquot pointer, flush LSN, spinlock protecting `li_buf`/`qli_dirty`, and the dirty-since-flush bit.
- Integration role: shared state between dquot core, AIL push code, and flush completion handling.
