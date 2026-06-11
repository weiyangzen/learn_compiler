# Research: sources/bpf-next/drivers/media/pci/b2c2/flexcop-dma.c

Source group: `group-002155-49d3cd7dca29`
Grouped report: `Docs/researches/groups/group-002155-49d3cd7dca29_research.md`

## `sources/bpf-next/drivers/media/pci/b2c2/flexcop-dma.c`
- Purpose: low-level DMA buffer lifecycle and register programming for FlexCop PCI DVB devices; allocates one coherent region and splits it into two half-buffers for ping-pong DMA.
- Important symbols: `flexcop_dma_allocate`, `flexcop_dma_free`, `flexcop_dma_config`, `flexcop_dma_xfer_control`, `flexcop_dma_control_timer_irq`, `flexcop_dma_config_timer`; DMA register fields are written through `flexcop_ibi_value` unions and `fc->read_ibi_reg`/`write_ibi_reg`.
- Dependencies: PCI DMA API (`dma_alloc_coherent`, `dma_free_coherent`), FlexCop register enums like `dma1_000`, `dma2_010`, and bit selectors `FC_DMA_1`, `FC_DMA_SUBADDR_0/1`.
- Integration role: this is the reusable DMA helper layer consumed by the PCI bus driver; `flexcop-pci.c` uses it to allocate both DMA channels, program SRAM destinations, start/stop transfers, and enable timer IRQ-driven streaming.
- Risks: allocation requires an even total `size`, then internally halves it; register programming shifts DMA addresses by 2 and stores size in 32-bit words, so caller assumptions about alignment and byte counts must match hardware; `flexcop_dma_remap` uses `(dma_idx & FC_DMA_1)` rather than strict equality, so mixed/invalid bitmasks could silently pick DMA1.
- Study notes: DMA1 appears to carry TS/media data while DMA2 is routed to CA/network paths; timer-based delivery is supported by disabling remap and programming `dmatimer`.
