# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf.c`
Purpose: top-level SR-IOV PF GT support for metadata allocation, control/service init, hardware enablement, restart work, and stop/sanitize helpers. Important symbols/config: `xe_gt_sriov_pf_init_early()`, `xe_gt_sriov_pf_init()`, `xe_gt_sriov_pf_init_hw()`, `xe_gt_sriov_pf_stop_prepare()`, `xe_gt_sriov_pf_restart()`, `xe_gt_sriov_pf_wait_ready()`, and the queued `restart` worker. Dependencies/integration: integrates PF config/control/service/migration subsystems, runtime PM, GT reset flow, and VF scratch-register sanitation. Risks/study: queued restart work must balance runtime-PM refs carefully, PF-only assertions are pervasive, and `CONFIG_PCI_IOV` compiles the whole feature away to stubs.
