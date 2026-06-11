# Research: sources/bpf-next/drivers/dma/ep93xx_dma.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/ep93xx_dma.c`
- Purpose: full dmaengine driver for Cirrus EP93xx, covering both M2P and M2M controller blocks, descriptor lifecycle, IRQ handling, and OF channel translation.
- Important symbols: `struct ep93xx_dma_engine`, `struct ep93xx_dma_chan`, `struct ep93xx_dma_desc`; hw hooks `hw_setup/hw_submit/hw_interrupt`; prep paths `ep93xx_dma_prep_dma_memcpy()`, `_prep_slave_sg()`, `_prep_dma_cyclic()`.
- Dependencies/integration: built on dmaengine cookies, tasklets, clk/IRQ management, OF DMA controller registration, and per-channel `dma_slave_config`. Software “flattens” descriptor chains because hardware lacks real linked descriptors.
- Risks/study notes: behavior differs sharply between M2P and M2M paths; `m2m_hw_interrupt()` relies on controller FSM state because DONE is unreliable. Shutdown/synchronize paths spin or `schedule()` until hardware settles, so this code is sensitive to stuck hardware. Descriptor reuse depends on `async_tx_test_ack()`, making ack discipline important for callers.
