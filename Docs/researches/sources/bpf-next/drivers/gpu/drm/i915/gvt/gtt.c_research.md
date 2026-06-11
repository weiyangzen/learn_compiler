# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/gtt.c

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/gtt.c`
- Purpose: implements the core of GVT graphics-memory virtualization: GGTT MMIO emulation, PPGTT shadow page tables, guest-to-host DMA mappings, GMA-to-GPA translation, scratch-page trees, and optional out-of-sync/post-shadow optimizations.
- Important symbols: `intel_gvt_ggtt_validate_range()` validates vGPU GM ranges; `gtt_type_table[]` defines page-table type relationships; `gen8_gtt_pte_ops`/`gen8_gtt_gma_ops` encode platform-specific entry handling and address indexing; `ppgtt_alloc_spt*()`, `ppgtt_populate_spt()`, `ppgtt_invalidate_spt()` manage shadow page tables; `ppgtt_handle_guest_write_page_table_bytes()` is the write-tracking/shadow-update hot path; `intel_vgpu_gma_to_gpa()` walks GGTT/PPGTT to resolve guest graphics addresses; `intel_vgpu_emulate_ggtt_mmio_{read,write}()` virtualize GGTT register accesses; `intel_vgpu_init_gtt()` / `intel_gvt_init_gtt()` build per-vGPU and global state.
- Dependencies: heavily tied to `gtt.h` types, DMA map/unmap helpers, page tracking, guest GPA read/write, engine submission state (`last_ctx` invalidation on GGTT writes), hardware macros like `GEN8_PAGE_PRESENT`, `GEN8_PDE_IPS_64K`, and host GGTT MMIO flushing via `GFX_FLSH_CNTL_GEN6`.
- Integration role: this is the memory-virtualization backbone for GVT. Display decoding, workload submission, and any guest register/context path that needs GM translation eventually depend on these mappings staying coherent.
- Risks: complexity is high and stateful. Notable sharp edges are partial GGTT PTE updates, 64K/2M page splitting, refcounted shadow-page invalidation, optional out-of-sync tracking, and many paths that assume gen8-style 64-bit entries. Large-page support is partial: 1G guest entries are explicitly unsupported, 64K shadowing is always split, and 2M may fall back to splitting.
- Study notes: read in layers: 1. type system and low-level PTE ops, 2. GGTT emulation, 3. PPGTT shadow SPT lifecycle, 4. optimization paths (`post_shadow`, out-of-sync pages), 5. MM object lifetime and translation API. The visible code is enough to reconstruct most invariants.
