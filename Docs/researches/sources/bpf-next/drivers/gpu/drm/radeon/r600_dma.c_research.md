# Research: sources/bpf-next/drivers/gpu/drm/radeon/r600_dma.c

Source group: `group-001784-686a516b6310`
Grouped report: `Docs/researches/groups/group-001784-686a516b6310_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r600_dma.c`
Purpose: low-level control of the asynchronous DMA ring for R600+ GPUs, including ring startup/shutdown, pointer management, self-tests, fence/semaphore emission, IB execution, and buffer-copy offload.

Important symbols/configuration:
- `r600_dma_get_rptr()`, `r600_dma_get_wptr()`, `r600_dma_set_wptr()` abstract DMA ring pointer MMIO/writeback handling.
- `r600_dma_resume()` programs ring base/size, writeback address, IB support, optional big-endian swap, and marks the ring ready after `radeon_ring_test()`.
- `r600_dma_stop()`/`r600_dma_fini()` disable the engine and tear down the ring.
- `r600_dma_ring_test()` and `r600_dma_ib_test()` verify the engine by writing `0xDEADBEEF` into writeback memory and polling for completion.
- `r600_dma_fence_ring_emit()` and `r600_dma_semaphore_ring_emit()` emit synchronization packets.
- `r600_dma_ring_ib_execute()` aligns the DMA ring to the required 8-DW boundary before emitting an indirect-buffer packet.
- `r600_copy_dma()` is the TTM-facing copy helper; it chunks copies to the packet count limit (`0xFFFE` dwords), synchronizes reservations, and returns a fence.

Dependencies/integration:
- Built on Radeon ring, IB, fence, sync, and writeback infrastructure plus MMIO register access macros.
- Uses ASIC callback metadata (`copy_ring_index`, `dma_ring_index`) and adjusts visible VRAM accounting when DMA is the active copy engine.
- This is the operational counterpart to the DMA IB parser in `r600_cs.c`.

Risks:
- Hardware sequencing is rigid; ordering of register writes and ring enablement is not obviously self-correcting.
- Busy-wait polling (`udelay`) is used for tests and lockup handling.
- Packet size/format assumptions are hard-coded; any mismatch with family-specific DMA packet ABI would corrupt command streams.

Study notes:
- Pair this with `r600_cs.c`’s `r600_dma_cs_parse()` to see both producer-side packet emission and consumer-side validation.
- The ring/IB test paths are good entry points for understanding minimal DMA packet structure.
