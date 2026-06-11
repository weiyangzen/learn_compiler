# Research: sources/bpf-next/drivers/soc/fsl/dpio/qbman-portal.h

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/qbman-portal.h`
- Purpose: public internal interface and data-structure definitions for QBMan software portals.
- Important symbols: portal descriptor/state structs (`qbman_swp_desc`, `qbman_swp`), descriptor layouts (`qbman_pull_desc`, `qbman_eq_desc`, `qbman_release_desc`), inline helpers for result classification and FQ/CDAN control, and query result structs.
- Dependencies/integration: shared by `qbman-portal.c` and `dpio-service.c`; imports frame-descriptor types from `soc/fsl/dpaa2-fd.h`.
- Risks: many helpers are inline ABI around packed hardware layouts; the API exposes low-level semantics like valid bits and queue/channel IDs directly.
- Study notes: `qbman_swp_mc_complete()` is simple busy-polling with a fixed loop count of 2000 iterations.
