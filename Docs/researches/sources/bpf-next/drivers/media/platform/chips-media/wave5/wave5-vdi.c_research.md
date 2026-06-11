# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vdi.c

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vdi.c`
- Purpose: lowest-level device-dependent interface for MMIO access and coherent/SRAM buffer management.
- Important symbols: `wave5_vdi_init/release`, `wave5_vdi_write_register`, `wave5_vdi_read_register`, `wave5_vdi_clear_memory`, `wave5_vdi_write_memory`, `wave5_vdi_allocate_dma_memory`, `wave5_vdi_free_dma_memory`, `wave5_vdi_allocate_array`, `wave5_vdi_allocate_sram`, `wave5_vdi_free_sram`.
- Dependencies: DMA coherent allocator, `gen_pool` SRAM allocator, Wave5 product-code helpers, and the `vpu_device`/`vpu_buf` types.
- Integration role: all higher Wave5 code goes through this layer for firmware image upload, work/task/FBC/MV buffer allocation, and raw register IO.
- Risks: `wave5_vdi_free_dma_memory()` treats `size == 0` as error, so callers must avoid “free if maybe allocated” without checking. `wave5_vdi_allocate_array()` does not roll back already-resized entries on mid-loop allocation failure. Source memory writes assume CPU-accessible coherent buffers only.
- Study notes: common memory size is selected by product code and allocated once per device; VCPU register clearing on init only happens if the VPU is not already running.
