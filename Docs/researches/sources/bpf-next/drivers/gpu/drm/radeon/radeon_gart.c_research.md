# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_gart.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_gart.c`
- Purpose: Common internal GART table allocation/pinning and page binding management.
- Important symbols/configuration: system-RAM table path `radeon_gart_table_ram_alloc()/free()`, VRAM table path `radeon_gart_table_vram_alloc()/pin()/unpin()/free()`, mapping ops `radeon_gart_bind()/unbind()`, lifecycle `radeon_gart_init()/fini()`.
- Dependencies: PCI DMA APIs, BO management for VRAM-backed tables, dummy page support from `radeon_device.c`, architecture-specific cache-attribute changes on x86, and ASIC-specific callbacks like `radeon_gart_set_page()` and `radeon_gart_tlb_flush()`.
- Integration role: Implements the software-maintained page table backing GPU GTT apertures, independent of exact ASIC programming details. Other code chooses table placement; this file manages the contents and shadow arrays.
- Risks: Assumes `PAGE_SIZE >= RADEON_GPU_PAGE_SIZE`; binding/unbinding writes both shadow `pages_entry[]` and live HW table if mapped. If the VRAM table is not mapped (`gart.ptr == NULL`), updates are deferred and replayed on next pin.
- Study notes: Distinguish CPU pages (`num_cpu_pages`) from GPU pages (`num_gpu_pages`); one CPU page may cover multiple GPU-page entries. The dummy page is the default fill value for unbound slots.
