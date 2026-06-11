# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.h`
- Purpose: exported PF control API for VF lifecycle, migration orchestration, FLR sync/wait, init/restart, and GuC notification processing.
- Important symbols: the header is the contract surface for PF callers; `xe_gt_sriov_pf_control_process_guc2pf()` is compiled out to `-EPROTO` without `CONFIG_PCI_IOV`.
- Dependencies/integration: consumed by PF control/debugfs/migration/service code and likely higher SR-IOV orchestration layers.
- Risks/study notes: note the split between trigger/process/finish calls for save/restore; callers must obey that sequencing and respect paused/stopped prerequisites enforced in the `.c` file.
