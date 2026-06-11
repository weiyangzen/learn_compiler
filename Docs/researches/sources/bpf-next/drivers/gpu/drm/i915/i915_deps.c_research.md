# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_deps.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_deps.c`
- Purpose: dynamic fence dependency collector for migration/unbind-like flows.
- Important symbols: `i915_deps_init()`, `i915_deps_fini()`, `i915_deps_add_dependency()`, `i915_deps_add_resv()`, `i915_deps_sync()`, and internal `i915_deps_grow()`.
- Dependencies/integration: dma-fence, dma-resv iteration, TTM operation context, and realloc-style array management.
- Risks: allocation failure falls back to synchronous waits, changing behavior under memory pressure. Duplicate-context coalescing relies on `dma_fence_is_later()`. Error paths finalize the whole collection.
- Study notes: starts with in-struct single-fence storage and grows only when needed.
