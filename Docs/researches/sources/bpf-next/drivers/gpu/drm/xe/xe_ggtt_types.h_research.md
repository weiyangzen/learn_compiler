# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ggtt_types.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ggtt_types.h`
Purpose: minimal typedef header for GGTT transform/set-PTE callbacks. Important symbols: `xe_ggtt_set_pte_fn`, `xe_ggtt_transform_cb`. Dependencies/integration: used by transform-based GGTT insertion for display/special mappings. Risks/study notes: no ownership or locking is encoded here; callers must follow `xe_ggtt.c` locking rules.
