# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gtt.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gtt.c`
- Purpose: core GT address-space helpers for GGTT/PPGTT lifetime, paging-structure allocation/mapping, scratch-page setup, and platform PAT/GTT workaround programming.
- Important symbols/configuration: `i915_ggtt_require_binder()`, `intel_vm_no_concurrent_access_wa()`, `alloc_pt_lmem()/alloc_pt_dma()`, `map_pt_dma*()`, `i915_address_space_init()`, `setup_scratch_page()`, `gtt_write_workarounds()`, `setup_private_pat()`. Platform branches key off `GRAPHICS_VER*`, `MEDIA_VER_FULL`, `HAS_64K_PAGES`, `HAS_PAGE_SIZES`, `IS_METEORLAKE`, `GT_MEDIA`.
- Dependencies/integration: operates on `struct i915_address_space` and GEM objects; ties into dma-resv sharing (`i915_vm_resv_get/put`), shrinker annotations, GGTT/PPGTT scratch pages, MMIO uncore writes, and VMA destruction paths. `__vm_create_scratch_for_read*()` creates GGTT-backed helper VMAs for read access.
- Risks/study notes: many branches are workaround-driven and generation-specific; scratch-page size/alignment is correctness-critical for 64K paging; VM teardown has delicate object-lifetime handling (`vm_ddestroy`, RCU object get failure path); Meteor Lake forces WC mapping for PTs as a temporary ATS workaround.
