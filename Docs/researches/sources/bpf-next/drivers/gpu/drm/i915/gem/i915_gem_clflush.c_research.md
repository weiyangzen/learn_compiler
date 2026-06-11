# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_clflush.c

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_clflush.c`
Purpose: flushes dirty CPU cache lines for GEM objects, optionally via deferred `dma_fence_work`. Important symbols are `__do_clflush()`, `clflush_work_create()`, and `i915_gem_clflush_object()`, with dependencies on frontbuffer flushing, object page pinning, reservation fences, and tracepoints. Integration role is CPU/GPU coherency maintenance when object caches are dirty; risks are async-vs-sync path differences, reliance on pinned pages for deferred work, and the subtle cache-domain short-circuit rules for stolen/coherent memory.
