# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.h`
- Purpose: monitor API surface for FLR cleanup, debugfs printing, and GuC->PF event processing.
- Important symbols: `xe_gt_sriov_pf_monitor_process_guc2pf()` stubbed to `-EPROTO` without `CONFIG_PCI_IOV`.
- Dependencies/integration: called by PF event dispatch and debugfs.
- Risks/study notes: minimal header; behavior is mostly in the `.c`.
