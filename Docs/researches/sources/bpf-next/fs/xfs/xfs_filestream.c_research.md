# Research: sources/bpf-next/fs/xfs/xfs_filestream.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_filestream.c`
- Implements filestream placement heuristics: associating parent directories with preferred AGs to keep related file allocations clustered while balancing free space.
- Core flow is lookup/create of MRU-backed associations keyed by parent inode, then AG selection via `xfs_filestream_pick_ag`; notable state is `pag->pagf_fstrms`, `m_filestream`, and low-space / userdata selection flags. Dependencies include MRU cache, per-AG free-space probing, parent dentry lookup, and block allocator adjacency hints.
- Risks are heuristic rather than correctness-only: AG contention, stale associations, and low-space fallback can degrade locality. Study note: the association lifetime is managed through MRU expiry and per-AG active references, not permanent inode metadata.
