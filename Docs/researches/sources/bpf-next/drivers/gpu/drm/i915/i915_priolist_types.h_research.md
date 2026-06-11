# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_priolist_types.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_priolist_types.h`
- Purpose: priority constants and node type for request priority queues.
- Important symbols: sentinel priorities `I915_PRIORITY_MIN/NORMAL/MAX`, special priorities `I915_PRIORITY_HEARTBEAT`, `I915_PRIORITY_DISPLAY`, `I915_PRIORITY_UNPREEMPTABLE`, and `I915_PRIORITY_BARRIER`; `struct i915_priolist` combines a request list with an rbtree node and integer priority.
- Integration role: the `I915_PRIORITY_UNPREEMPTABLE` comment is directly relevant to perf queries, stating that requests containing performance queries must not be preempted and are treated as effectively max priority once in execlist ports.
- Risks: these constants encode scheduler policy boundaries; changing them affects fairness and preemption semantics far beyond perf.
- Study notes: this file is type-only, but the perf-related comment explains why some OA/query work needs no-preempt behavior.
