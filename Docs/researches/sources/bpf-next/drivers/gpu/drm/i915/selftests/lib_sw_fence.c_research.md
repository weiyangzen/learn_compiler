# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/lib_sw_fence.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/lib_sw_fence.c`
Implements reusable software-fence helpers for selftests. `__onstack_fence_init()`/`onstack_fence_fini()` provide stack lifetime management; `timed_fence_*` wraps a `timer_list` that commits a fence on expiry; `heap_fence_*` builds refcounted heap-backed fences whose `FENCE_FREE` notification drops the extra reference and frees via RCU. Dependencies are `i915_sw_fence`, timers, kref, RCU, and fence debug helpers; integration role is giving tests deterministic fence primitives without duplicating lifetime code. Risk/study note: ownership is subtle, especially the heap fence’s initial refcount of 2 and the split between `FENCE_COMPLETE` and `FENCE_FREE`; misuse can leak or double-drop references.
