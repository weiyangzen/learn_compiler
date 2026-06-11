# Research: sources/bpf-next/fs/xfs/xfs_iwalk.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iwalk.c`
- Purpose: generic iterator framework for walking allocated inodes or raw inobt records across allocation groups, optionally with parallel workers.
- Important symbols: `struct xfs_iwalk_ag` holds per-walk state including cached inobt records and callback pointers; `xfs_iwalk_ag_start`, `xfs_iwalk_run_callbacks`, and `xfs_iwalk_ag` implement the cursor/cache/callback loop; public entrypoints are `xfs_iwalk`, `xfs_iwalk_threaded`, and `xfs_inobt_walk`.
- Integration/dependencies: depends on AGI/inobt access, perag iteration, empty transactions for safe recursive buffer locking, pwork threading, and inode-cluster readahead via `xfs_iwalk_ichunk_ra`.
- Risks: callbacks are allowed to do arbitrary work, so the walker cannot hold inobt cursor state across callback execution; that is why records are cached first. Corruption checks enforce monotonic forward progress through inobt records. Threaded mode hands perag references and empty transactions to worker contexts.
- Study notes: `xfs_iwalk_adjust_start` fakes already-walked inodes as free to support resume-in-the-middle semantics. Prefetch sizing intentionally caps memory/readahead to practical limits.
