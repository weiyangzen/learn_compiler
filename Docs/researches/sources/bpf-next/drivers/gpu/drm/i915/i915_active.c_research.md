# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_active.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_active.c`
- Purpose: generic GPU activity tracker spanning multiple timelines/fences. Tracks latest active fence(s), supports acquire/release lifecycle, waits, barriers, and lazy retirement.
- Important symbols: `struct active_node`, `__i915_active_init()`, `i915_active_add_request()`, `i915_active_acquire()`, `i915_active_release()`, `__i915_active_wait()`, `i915_request_await_active()`, barrier helpers, and `__i915_active_fence_set()`.
- Dependencies/integration: deep dependence on dma-fence semantics, i915 requests/timelines, rbtrees, workqueues, debugobjects, engine barrier tasks, and PM refs.
- Risks: concurrency-heavy code with RCU, fence locking, cmpxchg, per-active rbtrees, deferred retirement, and special “barrier” sentinel encoding via `ERR_PTR`. Bugs here would manifest as hangs, missed wakeups, dependency loops, or use-after-free.
- Study notes: conceptually split into three layers: per-timeline node lookup/cache, global active refcount/lifecycle, and barrier preallocation/attachment for kernel-context ordering.
