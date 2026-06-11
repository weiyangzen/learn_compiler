# Research: sources/bpf-next/fs/xfs/xfs_drain.h

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_drain.h`
- Purpose: declares the passive drain API and documents its concurrency rationale.
- Important symbols: `struct xfs_defer_drain`; under `CONFIG_XFS_DRAIN_INTENTS`, the group intent APIs are real; otherwise they degrade to direct group ref helpers/no-ops.
- Integration role: central abstraction for scrub/repair vs deferred-intent coordination.
- Study notes: comments explain the real invariant: the counter tracks whole deferred-work lifetimes across transaction rolls, not just individual low-level updates.
