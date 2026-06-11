# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem_gtt.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_gtt.c`
Purpose and integration: lower-level GTT helpers for DMA mapping pages and reserving/inserting address-space nodes. It sits beneath VMA binding and eviction logic.

Important symbols/config: `i915_gem_gtt_prepare_pages()` maps SG tables for DMA and retries after shrinker pressure; `finish_pages()` unmaps with an optional idle-map workaround. `i915_gem_gtt_reserve()` tries to place a node at an exact offset, using `i915_gem_evict_for_node()` if necessary. `i915_gem_gtt_insert()` performs ranged placement with alignment, optional random victim selection, and finally full eviction via `i915_gem_evict_something()`.

Risks and study notes: many invariants are enforced with `GEM_BUG_ON()`: size/alignment/page bounds and “not aliasing PPGTT VM.” The random-offset first try is a performance heuristic for huge eviction lists, not a correctness requirement. Pin flags like `PIN_NOEVICT`, `PIN_NOSEARCH`, `PIN_MAPPABLE`, and `PIN_HIGH` are central to behavior.
