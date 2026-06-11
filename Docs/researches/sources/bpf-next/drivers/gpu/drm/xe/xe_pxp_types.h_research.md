# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_types.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_types.h`
- Purpose: private PXP state/data definitions.
- Important symbols: `enum xe_pxp_status`, `struct xe_pxp_gsc_client_resources`, and `struct xe_pxp` with VCS resources, GSC resources, IRQ worker state, queue tracking, completions, and key counters.
- Integration role: central schema for all PXP code.
- Risks/study notes: queue list uses a spinlock while status uses a mutex; key counters intentionally do not handle wraparound.
