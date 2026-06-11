# Research: sources/bpf-next/fs/xfs/xfs_exchrange.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_exchrange.c`
- Implements `XFS_IOC_EXCHANGE_RANGE`, plus the two-phase commit helpers `xfs_ioc_start_commit` / `xfs_ioc_commit_range`; it bridges VFS `struct file`/byte-range validation with XFS block-map exchange via `xfs_exchmaps_*`.
- Core flow is `xfs_exchange_range` -> `xfs_exchrange_contents` -> `xfs_exchrange_prep` -> `xfs_exchrange_mappings`; notable controls are `XFS_EXCHANGE_RANGE_TO_EOF`, `XFS_EXCHANGE_RANGE_DRY_RUN`, `XFS_EXCHANGE_RANGE_DSYNC`, and private flags for ctime/mtime updates and freshness checking. Dependencies include inode IO/MMAP locking, quota reservation, reflink CoW cancellation, transaction/log commit, and fsnotify.
- Main risks are lock/flush ordering correctness, alignment handling for non-power-of-two realtime extents, quota retry paths (`QRETRY_IP1/IP2`), and freshness semantics based on inode number/generation/ctime/mtime snapshots. Study note: the code explicitly separates generic file-level validation from XFS-specific fork/mapping exchange, which is the cleanest entry point for understanding behavior.
