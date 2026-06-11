# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.c`
- Purpose: common GART management: dummy page setup, GART table allocation in RAM or VRAM, page binding/unbinding, and TLB invalidation.
- Important symbols/config: `amdgpu_gart_dummy_page_init()` DMA-maps the global TTM dummy read page for invalid mappings. `amdgpu_gart_table_ram_alloc()` builds an SG-backed BO from allocated system pages; `amdgpu_gart_table_vram_alloc()` creates a VRAM-resident kernel BO and initializes PTEs with default flags.
- Mapping logic: `amdgpu_gart_unbind()` replaces GART PTEs with dummy-page mappings; `amdgpu_gart_map()` and `amdgpu_gart_bind()` map system DMA pages; `amdgpu_gart_map_vram_range()` maps VRAM pages into GART; `amdgpu_gart_map_gfx9_mqd()` uses different memory types for the first MQD page vs control stack.
- TLB/flush role: `amdgpu_gart_invalidate_tlb()` barriers, flushes HDP when reset-domain lock is available, and flushes GPU TLBs for all enabled VM hubs.
- Dependencies: DMA mapping APIs, TTM BO creation/pinning, SG tables, per-ASIC PTE writer `amdgpu_gmc_set_pte_pde()`, TLB flush hooks, and DRM unplug guards via `drm_dev_enter()`.
- Risks/study notes: RAM-table allocation manually repurposes page `mapping` fields and creates an SG BO by hand, so cleanup ordering is delicate. Mapping helpers assume `adev->gart.ptr` stays valid and that callers respect CPU-page vs GPU-page granularity.
