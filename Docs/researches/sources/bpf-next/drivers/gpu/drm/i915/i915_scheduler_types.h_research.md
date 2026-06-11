# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler_types.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler_types.h`
- Purpose: core scheduler data structures for request attributes, dependency edges, and scheduling engines.
- Important symbols/config: `struct i915_sched_attr` (`priority`), `struct i915_sched_node` (lists of signalers/waiters, link, flags, semaphore mask), `struct i915_dependency` (edge metadata including `I915_DEPENDENCY_EXTERNAL/WEAK`), `struct i915_sched_engine` (RB-tree queue, tasklet, callbacks, priolist state).
- Dependencies/integration: embedded into `i915_request`; callback slots let different submission backends share the same dependency/priority machinery.
- Risks: flags mix dependency semantics and state propagation (`I915_SCHED_HAS_EXTERNAL_CHAIN`), so incorrect propagation can disable semaphore optimizations or change error semantics.
- Study notes: the long comment frames the scheduler as a DAG-maintenance system plus minimal backend timeslicing, which is the right mental model.
