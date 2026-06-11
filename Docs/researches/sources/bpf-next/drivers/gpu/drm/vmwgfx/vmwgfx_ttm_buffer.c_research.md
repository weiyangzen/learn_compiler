# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ttm_buffer.c

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ttm_buffer.c`
- Purpose: vmwgfx TTM backend glue for BO placement, page population, DMA mapping, GMR/MOB binding, migration, and iterator helpers over mapped pages/scatterlists.
- Important symbols: `vmw_vram_placement`, `vmw_sys_placement`, `vmw_piter_start()`, `vmw_ttm_map_dma()/unmap_dma()`, `vmw_ttm_bind()/unbind()`, `vmw_ttm_tt_create()`, `vmw_move()`, `vmw_bo_driver`, `vmw_bo_create_and_populate()`.
- Dependencies/integration: depends on vmwgfx GMR/MOB helpers, DMA API, TTM pools/resource managers, and BO move-notify hooks; it is the low-level memory transport layer backing surface/resource bindings.
- Risks/study notes: correctness depends on `map_mode` (`vmw_dma_alloc_coherent`, `vmw_dma_map_populate`, `vmw_dma_map_bind`) and on not violating DMA cache-coherency assumptions called out in comments. `vmw_move()` has several fast paths for TT-backed/system memory and must keep BO/resource notifications, bind/unbind, and memcpy moves consistent.
