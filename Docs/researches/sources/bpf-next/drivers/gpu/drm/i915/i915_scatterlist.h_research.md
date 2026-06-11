# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_scatterlist.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scatterlist.h`
- Purpose: SG iteration helpers plus refcounted SG-table type declarations.
- Important symbols/config: `struct sgt_iter`, `__sgt_iter()`, `__sg_next()`, iterator macros `__for_each_sgt_daddr`, `__for_each_daddr_next`, `for_each_sgt_page`, size helpers `i915_sg_dma_sizes()` and `i915_sg_segment_size()`, `struct i915_refct_sgt` and its get/put/init helpers.
- Dependencies/integration: wraps Linux scatterlist and DMA APIs; Xen PV handling in `i915_sg_segment_size()` is notable because it constrains maximum safe segment size for this driver’s DMA assumptions.
- Risks: iterator macros assume page-sized stepping/alignment semantics; misuse with partial-page expectations would be wrong. Xen PV special-casing documents a real coherency/bounce-buffer limitation.
- Study notes: `i915_refct_sgt` is a generic ownership wrapper, not just a table; callers should track `size` and `ops->release` semantics.
