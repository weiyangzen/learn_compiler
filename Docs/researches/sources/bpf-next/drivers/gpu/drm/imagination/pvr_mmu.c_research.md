# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_mmu.c

Source group: `group-001698-a0a011bfa226`
Grouped report: `Docs/researches/groups/group-001698-a0a011bfa226_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_mmu.c`
Purpose: implements the PowerVR GPU MMU core: cache-flush submission to firmware, DMA-backed page-table memory, raw MMU entry encoding, mirror page-table objects, and map/unmap traversal over scatter-gather memory.

Important symbols/configuration:
- `PVR_DEVICE_PAGE_SIZE` is translated at compile time into Rogue MMU page-size encodings via `ROGUE_MMUCTRL_PAGE_SIZE_X` and related range masks/shifts.
- `enum pvr_mmu_sync_level` plus `PVR_MMU_SYNC_LEVEL_{0,1,2}_FLAGS` track how deep page-table changes propagated.
- `pvr_mmu_flush_exec()` packages `ROGUE_FWIF_KCCB_CMD_MMUCACHE`, waits for completion, and hard-resets via `pvr_power_reset()` on failure.
- `struct pvr_mmu_backing_page` and `{init,fini,sync}` own the actual DMA-visible page-table storage (`alloc_page` + `vmap` + `dma_map_page`).
- Raw entry types `pvr_page_table_l{2,1,0}_entry_raw` document bit layouts and are written with `WRITE_ONCE`.
- Mirror objects `struct pvr_page_table_l{2,1,0}` keep software references, parent links, and `entry_count` refcount-like state.
- `struct pvr_mmu_context` owns the L2 root; `struct pvr_mmu_op_context` carries per-map/unmap traversal state, preallocated tables, free lists, and pending sync state.
- High-level entry points are `pvr_mmu_context_create/destroy()`, `pvr_mmu_op_context_create/destroy()`, `pvr_mmu_map()`, and `pvr_mmu_unmap()`.

Dependencies:
- Firmware/KCCB: `pvr_kccb_send_cmd()`, `pvr_kccb_wait_for_completion()`, `pvr_fw_object_get_fw_addr()`.
- Power/reset path: `pvr_power_reset()`, `pvr_device_lost()`.
- Linux DMA/MM APIs: `dma_map_page`, `dma_sync_single_for_device`, `vmap/vunmap`, `alloc_page`.
- Rogue register definitions from `pvr_rogue_mmu_defs.h`.
- SG DMA mappings via `struct sg_table` / `for_each_sgtable_dma_sg`.

Integration role:
- Supplies the VM-side page-table root DMA address to firmware with `pvr_mmu_get_root_table_dma_addr()`.
- Defers map-related flushes until op-context teardown or later job submission, but unmap teardown forces an MMU flush immediately.
- Uses mirror trees plus raw table writes so higher VM code can map/unmap without scanning raw tables every time.

Risks:
- `pvr_mmu_flush_exec()` always waits in the primary path, even when `wait == false`; the `wait` flag only affects the retry path, which does not match the function contract.
- `pvr_mmu_context_create()` allocates `ctx` and returns `ERR_PTR(err)` on `pvr_page_table_l2_init()` failure without freeing `ctx`.
- Level-0 table getters do not bounds-check variable-size L0 tables; callers must keep indices valid.
- `pvr_mmu_map()` converts any `pvr_mmu_op_context_set_curr_page()` failure into `-EINVAL`, hiding the original error.
- Preallocation counts in `pvr_mmu_op_context_create()` use `sgt_offset + size` directly; this looks conservative and may overallocate on boundary-aligned ranges.

Study notes:
- The code is structured around two representations of the same MMU tree: raw hardware layout and software “mirror” nodes.
- Sync discipline matters: leaf-first `pvr_mmu_op_context_sync_manual()` plus `wmb()` before linking new child tables is the key ordering story.
- `entry_count` drives recursive table removal: deleting the last L0 entry can cascade into L1 and then L2 cleanup.
