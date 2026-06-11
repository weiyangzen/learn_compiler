# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ag_resv.h

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ag_resv.h`
- Purpose: small public API for per-AG reservation support.
- Important symbols: declarations for `xfs_ag_resv_free`, `xfs_ag_resv_init`, `xfs_ag_resv_critical`, `xfs_ag_resv_needed`, and alloc/free reservation hooks; `xfs_perag_resv` maps `enum xfs_ag_resv_type` to the correct `struct xfs_ag_resv` inside `xfs_perag`.
- Dependencies: depends on `struct xfs_perag`, `struct xfs_alloc_arg`, and transaction types defined elsewhere.
- Integration role: lightweight shared header used by allocation and AG-management code to avoid duplicating reservation-field selection logic.
- Risks: `xfs_perag_resv` returns `NULL` for unsupported reservation types, so callers must already constrain `type` correctly.
- Study notes: this header is mostly important as the type/entry-point index for the implementation in `xfs_ag_resv.c`.
