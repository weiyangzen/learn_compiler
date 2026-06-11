# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_tasklet.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_tasklet.h`
- Purpose: small tasklet-state helper wrappers.
- Important symbols/config: `tasklet_lock()`, `tasklet_is_locked()`, `__tasklet_disable_sync_once()`, `__tasklet_is_enabled()`, `__tasklet_enable()`, `__tasklet_is_scheduled()`.
- Dependencies/integration: scheduler/backend code uses these to coordinate tasklet-driven submission paths.
- Risks: these helpers expose tasklet internals (`state`, `count`); misuse outside expected contexts can break tasklet synchronization assumptions.
- Study notes: `__tasklet_disable_sync_once()` increments disable count and only waits if transitioning from enabled.
