# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pat.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pat.c`
- Purpose: owns PAT selection, hardware programming, and dump formatting for multiple Xe GPU generations. It maps abstract cache levels/coherency/compression to platform-specific register encodings.
- Important symbols: per-platform tables (`xelp_pat_table`, `xehpc_pat_table`, `xelpg_pat_table`, `xe2_pat_table`, `xe3_*` variants), `struct xe_pat_ops`, `XE2_PAT()` encoder, `xe_pat_init_early()`, `xe_pat_init()`, `xe_pat_dump*_...()`, `xe_pat_index_get_*()` helpers.
- Dependencies/integration: uses `xe_device`/`xe_gt` platform detection, MMIO/MCR write helpers, GT type helpers, SR-IOV checks, forcewake for dumps, and exposes indices consumed by VM/page-table code (`xe->pat.idx[...]`).
- Risks/study notes: platform branching is strict and intentionally errors on unknown graphics versions; wrong table/index selection can corrupt caching/compression semantics subtly. Reserved Xe2/Xe3 entries are tracked with `.valid`; dumps annotate them. PTA/ATS programming differs by GT type and platform, so main/media asymmetry matters.
