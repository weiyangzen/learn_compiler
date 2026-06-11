# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_wait.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_wait.c`
Wait/priority helpers over reservation fences plus the `GEM_WAIT` ioctl. Core functions are `i915_gem_object_wait()`, `i915_gem_object_wait_priority()`, `i915_gem_fence_wait_priority[_display]()`, and `i915_gem_wait_ioctl()`; they walk `dma_resv` fences, boost i915 requests before waiting, convert nanosecond timeouts to jiffies carefully, and update remaining timeout for the ABI. Dependencies are dma-fence arrays/chains, dma-resv iterators, i915 scheduler hooks, and RPS boosting; integration role is CPU-side synchronization with GPU work and display-priority boosting. Risks: timeout accounting deliberately compensates for jiffies/ktime mismatch, and priority boosting only affects i915 fences, not external dma-fence producers.
