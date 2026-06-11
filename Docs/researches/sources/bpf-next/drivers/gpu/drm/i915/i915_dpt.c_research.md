# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_dpt.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dpt.c`
- Purpose: implements i915’s display page-table (DPT) object and address-space hooks.
- Important symbols: `struct intel_dpt`, `i915_dpt_to_vm()`, `i915_dpt_pin_to_ggtt()`, `i915_dpt_unpin_from_ggtt()`, `i915_dpt_offset()`, `i915_dpt_create()`, and exported `i915_display_dpt_interface`.
- Dependencies/integration: i915 address-space/vma framework, GGTT pin/iomap, LMEM/stolen/shmem object allocation, display runtime PM bookkeeping, and gen8 PTE encoding.
- Risks: `dpt_clear_range()` is empty, so unbind relies on a no-op clear path here. Pinning/iomap/wakeref flow is delicate. Object allocation falls back across multiple memory types with different properties.
- Study notes: the DPT is modeled as a special `i915_address_space` with `is_dpt=true`, custom bind ops, and a GEM object containing raw PTEs.
