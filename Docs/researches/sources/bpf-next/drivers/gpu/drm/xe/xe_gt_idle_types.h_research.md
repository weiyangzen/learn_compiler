# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_idle_types.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_idle_types.h`
Purpose: defines GT idle state enum and `struct xe_gt_idle`. Important symbols/config: `GT_IDLE_C0/C6/UNKNOWN`, `powergate_enable`, residency-extension counters, `raw_spinlock_t lock`, and callback hooks `idle_status` / `idle_residency`. Dependencies/integration: embedded in `xe_gt`; wired to GuC PC functions during init. Risks/study: callback-based design keeps policy generic but makes correctness depend on init-time function selection.
