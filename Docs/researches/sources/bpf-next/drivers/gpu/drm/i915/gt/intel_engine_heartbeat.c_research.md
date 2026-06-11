# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.c

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.c`
- Purpose: implements periodic heartbeat requests used to detect hangs, flush barrier work, and escalate request priority before resetting an engine.
- Important symbols: `intel_engine_init_heartbeat()`, `intel_engine_set_heartbeat()`, `intel_engine_pulse()`, `intel_engine_flush_barriers()`, internal `heartbeat()` worker, `next_heartbeat()`, `reset_engine()`.
- Dependencies: engine PM, kernel context request creation, scheduler priorities, hangcheck parameter, request submit/completion state, reset handling, delayed work.
- Integration role: liveness watchdog for active engines; ties scheduler behavior, preemption capability, and error handling together.
- Risks: heuristic behavior depends on heartbeat interval and preempt timeout; the code explicitly notes non-default heartbeat values can weaken reset precision; relies on kernel-context submission succeeding while the engine is active.
- Study notes: the escalation path is important: normal heartbeat -> reprioritize -> barrier priority -> reset if still stuck.
