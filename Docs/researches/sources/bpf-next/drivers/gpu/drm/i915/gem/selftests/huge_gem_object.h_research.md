# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/huge_gem_object.h

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/huge_gem_object.h`
Declares the selftest constructor plus inline accessors for “physical” vs DMA-visible sizes. It depends on `drm_i915_gem_object` layout (`scratch`, `base.size`) and is purely test scaffolding. The distinction between `phys_size` and `dma_size` is the key concept to remember when reading the selftest backend.
