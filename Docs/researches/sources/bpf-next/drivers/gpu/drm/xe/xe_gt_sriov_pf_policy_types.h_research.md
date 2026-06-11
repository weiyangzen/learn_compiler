# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy_types.h`
- Purpose: defines PF policy data structures and scheduler-group mode enum.
- Important symbols: `enum xe_sriov_sched_group_modes`, `struct xe_gt_sriov_scheduler_groups`, `struct xe_gt_sriov_guc_policies`, `struct xe_gt_sriov_pf_policy`.
- Dependencies/integration: scheduler-group layout uses `struct guc_sched_group` from GuC scheduler ABI.
- Risks: modes array is indexed by enum values, so adding modes requires updating provisioning/init logic; comments note `groups == NULL` means all engines in one group.
- Study notes: useful schema for understanding what debugfs policy files are mutating.
