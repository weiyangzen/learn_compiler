# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration_types.h`
- Purpose: defines per-VF migration state stored in PF metadata.
- Important symbols: `struct xe_gt_sriov_migration_data` with `ptr_ring ring` and `save.{data_remaining,vram_offset}`.
- Dependencies/integration: owned by `struct xe_gt_sriov_metadata`.
- Risks/study notes: only save-side progress is stored here; restore progress is inferred from ring contents and PF control state bits.
