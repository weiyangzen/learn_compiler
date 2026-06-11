# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_memory_region.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_memory_region.c`
- Purpose: creates, probes, tests, looks up, debugs, and destroys i915 memory-region abstractions across system/local/stolen memory.
- Important symbols: `intel_memory_region_create()`, `intel_memory_regions_hw_probe()`, `intel_memory_regions_driver_release()`, `intel_memory_region_lookup()`, `intel_memory_region_by_type()`, `intel_memory_region_reserve()`, and the optional I/O-backed memory tests `iomemtest()` / `iopagetest()`.
- Dependencies/configuration: relies on per-region setup helpers (`i915_gem_ttm_system_setup`, `i915_gem_shmem_setup`, stolen-memory setup helpers), TTM buddy reservation, GEM flush helpers, debug/memtest params, and region resource descriptors.
- Integration role: central registry for memory backends exposed to GEM objects and placement code.
- Risks: memtest writes directly through ioremap WC and can fault if the region is misdescribed; hw probe partially initializes multiple region types and must unwind correctly on failure; some regions are optional and stored into `i915->mm.stolen_region`.
- Study notes: the region model separates addressable allocation range (`region`) from optional CPU-I/O mapping range (`io`). Probe flow is per-region-id rather than per-`intel_memory_type`.
