# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_dsb_buffer.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dsb_buffer.c`
Purpose and integration: implements the display-side DSB buffer backend exposed through `i915_display_dsb_interface`. It creates a GGTT-pinned command buffer that display code can write/read/fill and then flush for hardware consumption.

Important symbols/config: private `struct intel_dsb_buffer` stores mapped CPU pointer, VMA, and buffer size; `intel_dsb_buffer_create()` allocates either LMEM contiguous storage or internal memory, pins into GGTT, WC-maps it, and returns an opaque buffer; interface methods provide GGTT offset, indexed read/write/fill, cleanup, and `flush_map`.

Risks and study notes: `intel_dsb_buffer_fill()` uses `memset()` with a `u32 val`, so it fills bytes, not 32-bit words; callers must expect byte-repeated semantics. Allocation path diverges on `HAS_LMEM()`, and cleanup assumes VMA/map ownership via `i915_vma_unpin_and_release(..., I915_VMA_RELEASE_MAP)`. This is a thin adapter layer over GEM/VMA primitives.
