# Research: sources/bpf-next/fs/xfs/scrub/reap.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/reap.c`
- Purpose: disposes of old metadata blocks after repair, carefully distinguishing crosslinked blocks from singly owned ones and combining buffer invalidation with deferred rmap/refcount/free operations.
- Important symbols: `xrep_reap_agblocks`, `xrep_reap_fsblocks`, `xrep_reap_rtblocks`, `xrep_reap_ifork`, plus a large set of internal helpers for selection, buffer invalidation, defer/roll thresholds, and AG/rtgroup-specific reap loops.
- Dependencies/integration: deeply tied to XFS rmap/refcount/free-space machinery, deferred intents (`EFI`, `RUI`, `CUI`, `BUI` families), per-AG/per-rtgroup locks, bitmap walkers, and buffer-cache scans to invalidate stale metadata buffers before frees.
- Risks/study notes: this is crash-consistency-sensitive code. It explicitly budgets transaction log reservation between deferred intents and buffer invalidations, and many comments describe which exact metadata sequence is safe for crosslinked vs non-crosslinked extents. The file/fork reap path is especially subtle because buffer aliasing is imperfectly detectable.
