# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_engine_activity_types.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_engine_activity_types.h`
Purpose: defines the in-memory cache/state for engine activity accounting. Important symbols: `struct engine_activity` (live derived counters plus cached GuC snapshots), `struct engine_activity_group` (2D `[class][instance]` array), `struct engine_activity_buffer` (activity + metadata BOs), and top-level `struct xe_guc_engine_activity`. Dependencies/integration: imports GuC ABI layout from `xe_guc_fwif.h`; implementation code indexes this state using GuC engine class/instance numbering. Risks/study notes: array sizes are fixed by `GUC_MAX_ENGINE_CLASSES` and `GUC_MAX_INSTANCES_PER_CLASS`, so ABI mismatches or unexpected engine topology changes would surface here first.
