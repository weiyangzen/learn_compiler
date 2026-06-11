# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_engine_activity.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_engine_activity.h`
Purpose: public API for engine activity initialization, support checks, global enablement, per-function stats toggling, and tick queries. Important symbols: `xe_guc_engine_activity_init()`, `xe_guc_engine_activity_enable_stats()`, `xe_guc_engine_activity_active_ticks()`, `xe_guc_engine_activity_total_ticks()`. Dependencies/integration: forward declarations only, with consumers expected to pass `xe_guc` and `xe_hw_engine`. Risks/study notes: callers must distinguish `*_supported()` from runtime enablement; unsupported paths deliberately return zero rather than hard errors.
