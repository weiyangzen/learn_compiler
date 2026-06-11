# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.h`
- Purpose: declares PF debugfs registration/population helpers.
- Important symbols: `xe_gt_sriov_pf_debugfs_register()` and `xe_gt_sriov_pf_debugfs_populate()`.
- Dependencies/integration: under `!CONFIG_PCI_IOV`, only `register()` gets a stub; there is no stub for `populate()`, implying callers are expected to gate usage elsewhere.
- Risks/study notes: asymmetric stubbing is worth remembering when tracing build-time configuration paths.
