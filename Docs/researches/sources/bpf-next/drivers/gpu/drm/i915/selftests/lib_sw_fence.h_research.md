# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/lib_sw_fence.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/lib_sw_fence.h`
Header for the selftest fence helper library. It exposes the lockdep-aware `onstack_fence_init` macro, `timed_fence` wrapper type, and heap-fence factory/destructor APIs. Dependencies are minimal (`timer.h`, `i915_sw_fence.h`); integration role is convenience and consistent stack-vs-heap fence setup across tests. Study note: the macro shape shows lock-class separation is important for test lockdep signal quality.
