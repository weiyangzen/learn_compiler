# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_vma.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_vma.c`
Purpose: mock and live tests for VMA creation, pinning semantics, remapped/rotated views, and partial views.

Important symbols/configuration: `checked_vma_instance()` validates `i915_vma_instance()`/`i915_vma_compare()` consistency; `igt_vma_create()` cross-produces objects and contexts; `igt_vma_pin1()` enumerates valid/invalid GGTT pin modes; `igt_vma_rotate_remap()` and `igt_vma_partial()` verify synthetic SG layouts and view lookup reuse; live `igt_vma_remapped_gtt()` writes through remapped/rotated GGTT mappings and validates backing object contents.

Dependencies/integration: uses mock contexts/GGTT, VMA pin/unbind paths, rotated/remapped plane metadata, GGTT iomaps, and runtime PM for live mapping.

Risks: these tests codify subtle size/node expectations for alternate views; failures may come from SG construction, VMA caching, or mapping aliasing. The live remap test assumes mappable GGTT aperture.

Study notes: strong reference for how i915 models non-normal views and when `vma->pages` may intentionally differ from `obj->mm.pages`.
