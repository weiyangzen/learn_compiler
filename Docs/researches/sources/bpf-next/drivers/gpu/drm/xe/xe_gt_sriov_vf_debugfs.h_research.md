# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.h`
- Purpose: declares VF debugfs registration entry point.
- Important symbols: `xe_gt_sriov_vf_debugfs_register()`.
- Dependencies/integration: used by GT debugfs setup for VF devices.
- Risks/study notes: no build-time stubbing here; caller selection must already be VF-specific.
