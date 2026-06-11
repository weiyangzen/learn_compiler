# Research: sources/bpf-next/drivers/dma/mv_xor.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mv_xor.c`
- Purpose: Marvell XOR engine driver exposing XOR, memcpy, and interrupt offload through async_tx/dmaengine, with support for Orion, Armada 38x, and Armada 37xx variants.
- Important symbols: descriptor life cycle revolves around `mv_xor_desc_slot`, `mv_desc_init()/mv_desc_set_src_addr()/mv_desc_set_next_desc()`, per-channel lists (`free_slots`, `allocated_slots`, `chain`, `completed_slots`), and `mv_chan_slot_cleanup()` which reconciles software queues with hardware descriptor status; probe-time self-tests validate both memcpy and XOR paths.
- Dependencies/integration: integrates MBUS window programming for non-DRAM addresses, per-channel IRQs, optional clock gating, DT child nodes or platform data for channel capability masks, and async_tx dependency chaining; `MV_XOR_THRESHOLD` batching is effectively disabled by being `1`.
- Risks/study notes: error paths in `mv_xor_prep_dma_xor()` can return `NULL` after a slot has already been allocated, leaking it from the pool; channel registration is silently skipped once `mv_xor_engine_count >= max_engines`, so platform behavior depends on CPU count and probe ordering; suspend/resume restores config/mask registers but assumes DMA quiescence comes from higher layers.
