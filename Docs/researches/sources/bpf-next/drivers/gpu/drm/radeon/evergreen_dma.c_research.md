# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen_dma.c

Source group: `group-001778-3dc1fd22f48b`
Grouped report: `Docs/researches/groups/group-001778-3dc1fd22f48b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen_dma.c`
- Purpose: DMA-ring support for Evergreen-class GPUs: emit fences, execute DMA IBs, perform BO/page copies through the DMA engine, and detect DMA lockups.
- Important symbols/configuration: `evergreen_dma_fence_ring_emit()` writes a `DMA_PACKET_FENCE`, optional trap, and HDP coherency flush sequence. `evergreen_dma_ring_ib_execute()` optionally updates WB `next_rptr`, pads to the required 8-DW boundary, then emits a `DMA_PACKET_INDIRECT_BUFFER`. `evergreen_copy_dma()` breaks large copies into `0xFFFFF`-DW chunks because the packet count field is bounded.
- Dependencies: uses ring primitives (`radeon_ring_write`, `radeon_ring_lock`, `radeon_ring_unlock_commit/undo`), fence/sync helpers (`radeon_fence_emit`, `radeon_sync_*`), writeback state (`rdev->wb.enabled`), and reset helpers (`evergreen_gpu_check_soft_reset`, `radeon_ring_test_lockup`).
- Integration role: this is the execution-side companion to the DMA packet parsers in `evergreen_cs.c`. It constructs exactly the packet forms that the parser later accepts, and it is also used by the TTM move path via the ASIC copy callback.
- Risks: alignment is hardware-sensitive; `evergreen_dma_ring_ib_execute()` relies on precise ring padding rules. Copy size accounting is in dwords while public inputs are pages/bytes, so unit mistakes would be catastrophic. Fence emission failure must unwind ring lock state correctly.
- Study notes: the file is small but operationally important; follow the packet fields written here alongside `evergreen_dma_cs_parse()` to understand the DMA ABI end to end.
