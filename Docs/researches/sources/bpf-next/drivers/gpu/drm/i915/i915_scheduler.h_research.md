# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler.h`
- Purpose: public scheduler helpers and lightweight inline lifecycle/locking utilities.
- Important symbols/config: priolist iteration macros, dependency APIs, `i915_schedule()`, priolist free helpers, scheduler-engine refcount helpers, emptiness/reset helpers, BH-safe active-lock helpers around tasklets, debug display entrypoint `i915_request_show_with_schedule()`.
- Dependencies/integration: fronts the types in [`i915_scheduler_types.h`](#sourcesbpf-nextdriversgpudrmi915i915_scheduler_typesh) and the backend tasklet abstraction in `i915_tasklet.h`.
- Risks/study notes: `i915_sched_engine_active_lock_bh()` disables local softirqs before taking the tasklet lock; callers must pair it correctly to avoid deadlock or latency spikes.
