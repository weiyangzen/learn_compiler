# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_ccs_mode.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_ccs_mode.c`
Purpose: manages configurable compute-slice to CCS-engine mapping and exposes it through sysfs. Important symbols/config: `__xe_gt_apply_ccs_mode()`, `xe_gt_apply_ccs_mode()`, `ccs_mode_store()`, `num_cslices_show()`, `ccs_mode_show()`, and the per-GT `ccs_mode` / `num_cslices` attributes. Dependencies/integration: programs `CCS_MODE` MMIO, updates user-engine accounting, forces a GT reset on mode change, and coordinates with SR-IOV PF lockdown. Risks/study: writes are allowed only with no open DRM clients, configuration must evenly divide available compute slices, and default/non-default transitions affect PF/VF policy via lockdown.
