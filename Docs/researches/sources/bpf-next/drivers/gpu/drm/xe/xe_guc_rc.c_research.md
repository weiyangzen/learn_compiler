# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_rc.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_rc.c`
Purpose: controls GuC ownership of Render C-state management independently from the broader SLPC frequency logic. Important symbols: `guc_action_setup_gucrc()`, `xe_guc_rc_enable()`, `xe_guc_rc_disable()`, and devm cleanup via `xe_guc_rc_fini_hw()`. Dependencies/integration: GuC CT action `GUC_ACTION_HOST2GUC_SETUP_PC_GUCRC`, `xe_guc_pc` skip policy, host GT idle helpers for C6 enable/disable, and force-wake. Risks/study notes: PVC is special-cased to avoid firmware control, and the enable path diverges based on `skip_guc_pc`; RC ownership is therefore platform/policy dependent rather than a simple on/off switch.
