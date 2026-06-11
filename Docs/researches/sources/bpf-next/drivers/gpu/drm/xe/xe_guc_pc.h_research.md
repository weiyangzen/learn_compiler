# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pc.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pc.h`
Purpose: public API for GuC PC/SLPC lifecycle, frequency control, RC residency queries, power profiles, and temporary flush caps. Important symbols: `xe_guc_pc_start/stop/init`, min/max/current/RP getters, `xe_guc_pc_set_power_profile()`, `xe_guc_pc_apply_flush_freq_limit()`, `xe_guc_pc_remove_flush_freq_limit()`. Dependencies/integration: exposes `enum xe_gt_idle_state`-returning APIs and the `xe_guc_pc` opaque state. Risks/study notes: the surface area is broad, but many operations are only meaningful when `skip_guc_pc` is false and GuC has reached the running state.
