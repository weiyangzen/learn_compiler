# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pc_types.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pc_types.h`
Purpose: state definition for the GuC PC subsystem. Important symbols: shared-data BO pointer, `flush_freq_limit` atomic, fused/user/stashed frequency fields, `freq_lock`, `freq_ready`, and cached `power_profile`. Dependencies/integration: this state is mutated by start/stop/frequency APIs and by workaround paths like flush capping. Risks/study notes: there is no explicit field for current SLPC state beyond the shared BO contents, so higher-level code relies on `freq_ready` plus live firmware queries rather than cached state.
