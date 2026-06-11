# Research: sources/bpf-next/drivers/accel/habanalabs/common/memory.c

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/memory.c`
- Purpose: the driver’s core memory subsystem: device DRAM allocation, host-userptr pin/map, VA range reservation, MMU map/unmap, dma-buf export, HW block mmap, timestamp-buffer allocation, and VM init/fini.
- Important symbols/config: DRAM pool via `gen_pool` and `phys_pg_pack_handles`; VA-range allocator around `hl_va_range` plus `get_va_block`/`add_va_block`; mapping paths `map_device_va()` / `unmap_device_va()`; userptr conversion `init_phys_pg_pack_from_userptr()`; dma-buf export path `export_dmabuf_from_addr()`; memory ioctl entry `hl_mem_ioctl()`.
- Dependencies: MMU helpers (`hl_mmu_*`), DMA-BUF core, SG tables, `pin_user_pages_fast`, PCI P2P DMA for exported DRAM, the per-file memory manager for timestamp buffers, and ASIC properties for page sizes/ranges/BAR layout.
- Integration role: this file is the memory ABI backend for `HL_MEM_OP_*`. It tracks DRAM allocations by handle, turns host or DRAM backing into physical page packs, reserves device VA space, programs the MMU, and records mappings in `ctx->mem_hash` for later unmap/export.
- Risks: memory accounting in non-VM DRAM mode explicitly trusts user input; hint-address handling is delicate because alignment, reserved hint ranges, and source-page offsets can force silent hint rejection unless `HL_MEM_FORCE_HINT` is set; dma-buf export only works when exported DRAM pages are reachable through the device BAR and the importer supports peer-to-peer DMA.
- Study notes: this is the best file for understanding the driver’s address model. Separate it mentally into four layers: physical DRAM pool, pinned host/userptr, virtual-range allocator, and MMU mapping/export plumbing.
