# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ag.h

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ag.h`
- Purpose: public per-AG interface and inline helpers.
- Important symbols: `struct xfs_perag` caches AGF/AGI-derived counters, inode search hints, reservation state, geometry bounds, and kernel-only caches/work items; `XFS_AGSTATE_*` bits track AGF/AGI initialization, metadata preference, inode allowance, and AGFL reset requirement; helpers like `xfs_perag_get/grab/put/rele`, `xfs_verify_agbno`, `xfs_verify_agino`, `xfs_ag_contains_log`, and wrap-around iterators support common AG traversal patterns.
- Dependencies: built on `struct xfs_group`; relies on mount geometry and macros from broader XFS headers.
- Integration role: shared contract for almost all AG-aware code. Allocation, inode, scrub, and growfs logic all use this header to access cached AG state and iteration helpers.
- Risks: there are two reference models, passive (`get/put`) and active (`grab/rele`); mixing them incorrectly would break lifetime semantics. Geometry verification helpers depend on precalculated `agino_min/agino_max` being kept current.
- Study notes: understand `pag_group`, `pag_mount`, and `pag_agno` first, then the opstate bits, then the wrap iteration macros used by allocation scans.
