# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_vma.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma.h`
- Purpose: public/internal interface for VMA operations plus fast inline helpers for flags, pinning, offsets, GGTT traits, iomap/fence helpers, and active-resource access.
- Important symbols: `i915_vma_move_to_active()`, `i915_vma_pin[_ww]()`, `i915_vma_unbind[_async]()`, `i915_vma_sync()`, `i915_vma_get_current_resource()`, plus inline accessors such as `i915_vma_offset()`, `i915_vma_size()`, `i915_vma_is_ggtt()`, `i915_vma_is_bound()`, `i915_vma_pin_count()`.
- Dependencies/configuration: depends on `i915_vma_types.h` for struct layout, `i915_vma_resource.h` for resource handoff, `i915_active.h`, request/fence types, and DRM MM allocation state.
- Integration role: defines the contract used by other i915 subsystems to manipulate VMAs without duplicating flag arithmetic or layout knowledge.
- Risks: many helpers assume preconditions such as allocated `drm_mm_node`, GGTT-only use, or caller-held locks; misuse can trip `GEM_BUG_ON()` rather than return errors.
- Study notes: treat `flags` as a packed field carrying pin count and state bits. The inline math around guard pages (`__i915_vma_offset/size`) is central to understanding why `node.start/node.size` differ from GPU-visible range.
