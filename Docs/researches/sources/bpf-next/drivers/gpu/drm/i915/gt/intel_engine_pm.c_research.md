# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_pm.c

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_pm.c`
- Purpose: handles per-engine wakeref transitions, park/unpark sequences, kernel-context switch on idle, heartbeat/breadcrumb parking, pinned-context resets, and GSC idle-message enablement.
- Important symbols: `intel_engine_init__pm()`, `__engine_unpark()`, `__engine_park()`, `switch_to_kernel_context()`, `intel_engine_reset_pinned_contexts()`, `wf_ops`.
- Dependencies: wakeref framework, heartbeat, breadcrumbs, context reset hooks, request creation/queueing, GT PM, idle barriers, GSC power registers.
- Integration role: synchronizes engine runtime power management with execution state so that the engine parks only from a known-safe context and unpark resets stale kernel context state.
- Risks: park path relies on subtle serialization between PM, request retirement, and timeline active counts; failure to switch to kernel context leaves the engine busy and defers parking.
- Study notes: this file is the reason kernel contexts are permanently pinned and special-cased throughout the engine subsystem.
