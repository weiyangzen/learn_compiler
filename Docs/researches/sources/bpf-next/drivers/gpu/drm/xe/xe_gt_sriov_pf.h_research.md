# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf.h`
Purpose: PF SR-IOV public API with compile-time stubs when `CONFIG_PCI_IOV` is off. Important symbols: PF init/init_hw/stop/restart/wait-ready/sanitize helpers and scheduler-group query. Dependencies/integration: included by GT init/reset code without forcing ifdefs at call sites. Risks/study: stubbed-out behavior means callers must tolerate no-op success on non-SR-IOV builds.
