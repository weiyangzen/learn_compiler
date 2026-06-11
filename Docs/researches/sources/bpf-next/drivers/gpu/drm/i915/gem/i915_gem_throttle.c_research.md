# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_throttle.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_throttle.c`
Implements `DRM_IOCTL_I915_GEM_THROTTLE` by walking all contexts owned by a file and waiting on sufficiently old requests. Core logic uses a 20ms cutoff (`DRM_I915_THROTTLE_JIFFIES`), iterates timelines per engine, finds the newest incomplete request older than the cutoff, and waits interruptibly on it. Dependencies include per-file context XA storage, timeline request lists, and GT wedge detection; integration role is userspace pacing/backpressure rather than memory management. Risk: behavior depends on emitted-jiffies age and current context topology, so it is approximate throttling rather than a hard “all prior GPU work completed” barrier.
