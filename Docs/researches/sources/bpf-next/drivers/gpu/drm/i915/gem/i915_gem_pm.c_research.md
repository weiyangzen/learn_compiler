# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_pm.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_pm.c`
Suspension/hibernation orchestration for GEM and LMEM-backed objects. `i915_gem_suspend()`, `i915_gem_suspend_late()`, `i915_gem_freeze[_late]()`, `i915_gem_resume()`, and `i915_gem_backup_suspend()` coordinate request retirement, workqueue draining, GT suspend/resume, shrinkers, cache flushes, and TTM LMEM backup/restore via `i915_ttm_*_region()`. Dependencies are GT PM hooks, runtime PM, memory-region iteration, and x86 `wbinvd_on_all_cpus()`; integration role is the top-level PM bridge between GEM object state and GT/device power state. Risks center on ordering: objects must be CPU-coherent before hibernation image capture, and LMEM backup has multi-phase fallback paths with recovery on failure.
