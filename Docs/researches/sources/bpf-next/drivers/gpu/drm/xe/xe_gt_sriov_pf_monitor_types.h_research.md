# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor_types.h`
- Purpose: defines per-VF PF monitor storage.
- Important symbols: `struct xe_gt_sriov_monitor` with `guc.events[XE_GUC_KLV_NUM_THRESHOLDS]`.
- Dependencies/integration: embedded in `xe_gt_sriov_metadata`.
- Risks/study notes: simple fixed-size counter array keyed by threshold enum index.
