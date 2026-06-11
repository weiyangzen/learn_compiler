# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_dmabuf.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_dmabuf.h`
Purpose: public declarations for GEM dma-buf import/export hooks. Important symbols are `i915_gem_prime_import()` and `i915_gem_prime_export()`. Integration role is a small interface layer between GEM core and PRIME/dma-buf users; study note is that nearly all real behavior is in the `.c` file’s ops table and imported-object ops.
