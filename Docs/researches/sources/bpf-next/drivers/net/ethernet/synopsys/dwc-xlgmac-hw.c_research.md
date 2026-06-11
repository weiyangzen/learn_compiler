# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-hw.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-hw.c`
Large hardware backend for XLGMAC: DMA/MTL/MAC programming, descriptor formatting/parsing, flow control, VLAN/RSS/filtering, MMC stats, interrupt enable/disable, speed selection, and reset/init sequencing through `xlgmac_init_hw_ops()`. It is the core hardware contract for the whole driver; visible high-risk spots are `xlgmac_enable_dma_interrupts()` computing `dma_ch_ier` but writing `dma_ch_isr` to `DMA_CH_IER`, and `xlgmac_flush_tx_queues()` polling a stale `regval` without rereading the register.
