# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control_types.h`
- Purpose: defines PF per-VF control state storage and the control worker container.
- Important symbols: `enum xe_gt_sriov_control_bits` enumerates the whole PF-visible VF state machine; `struct xe_gt_sriov_control_state` carries `state` bitmap, `completion done`, and queue `link`; `struct xe_gt_sriov_pf_control` holds the worker and pending list.
- Dependencies/integration: the enum values are used directly as bit indices throughout `xe_gt_sriov_pf_control.c`; `XE_GT_SRIOV_NUM_STATES` sizes the bitmap.
- Risks: bit `0` is intentionally unused because `WIP` starts at `1`; adding new states requires auditing debug string tables, cleanup paths, and worker dispatch ordering.
- Study notes: this file is the best compact map of all internal PF control substates.
