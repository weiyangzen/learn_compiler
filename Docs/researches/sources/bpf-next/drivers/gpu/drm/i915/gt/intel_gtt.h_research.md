# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gtt.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gtt.h`
- Purpose: main GT/MMU interface and type definitions for page tables, address spaces, GGTT/PPGTT, PTE/PDE encodings, PAT bits, and helper APIs.
- Important symbols/configuration: page-size constants (`I915_GTT_PAGE_SIZE_*`), generation-specific PTE/PDE bits/macros, `struct i915_address_space`, `struct i915_page_table`, `struct i915_page_directory`, `struct i915_ggtt`, `struct i915_ppgtt`, `struct i915_vma_ops`, `PTE_READ_ONLY`, `PTE_LM`, and helpers like `i915_vm_is_4lvl()`, `i915_pte_count()`, `i915_page_dir_dma_addr()`.
- Dependencies/integration: includes DRM MM, dma-resv, GEM/VMA/resource types, reset/selftest hooks, and memory-region typing; exposes the function-pointer surface that backend implementations (`gen6_ppgtt`, `gen8_ppgtt`, GGTT code) must fill.
- Risks/study notes: this header is effectively a cross-module ABI inside i915 GT code; layout/semantics of `i915_address_space` and PTE macros drive all VM code. The typed `px_*` macro family is clever but brittle if passed unexpected types.
