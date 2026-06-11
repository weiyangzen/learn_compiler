# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler.c`
- Purpose: dependency-graph aware priority scheduler support for requests.
- Important symbols/config: global `schedule_lock`, per-engine priolist lookup `i915_sched_lookup_priolist()`, priority propagation core `__i915_schedule()`, dependency management (`i915_sched_node_add_dependency()`, `i915_sched_node_fini()`), scheduler object lifecycle `i915_sched_engine_create()` and module init/exit.
- Dependencies/integration: operates on `i915_sched_node` embedded in requests, uses engine `sched_engine` callbacks (`schedule`, `kick_backend`, `bump_inflight_request_prio`), and feeds backend submission queues.
- Risks: priority propagation walks a potentially large DAG and relies on lock ordering between `schedule_lock` and per-engine locks, including unstable virtual-engine ownership. Allocation failure for priolists degrades behavior by disabling priolist scheduling (`no_priolist`) and reverting toward FIFO.
- Study notes: the non-recursive DFS comment explains the core algorithm well; this file manages dependency-aware reprioritization, not full execution itself.
