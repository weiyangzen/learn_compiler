# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_helpers.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_helpers.h`
- Purpose: small GT-scoped PF helper layer that forwards to device-level SR-IOV PF helpers.
- Important symbols: `xe_gt_sriov_pf_assert_vfid`, `xe_gt_sriov_pf_get_totalvfs()`, `xe_gt_sriov_pf_master_mutex()`.
- Dependencies/integration: used widely by PF control/policy/monitor code to avoid repeating `gt_to_xe(gt)` conversions.
- Risks/study notes: no logic here, but it signals that VF-ID validation and PF master locking are device-global concepts wrapped at GT granularity.
