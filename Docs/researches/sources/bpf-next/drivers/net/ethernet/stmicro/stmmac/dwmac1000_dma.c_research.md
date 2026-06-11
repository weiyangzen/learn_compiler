# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000_dma.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000_dma.c`
- GMAC DMA backend `dwmac1000_dma_ops`: AXI tuning, per-channel init, RX/TX descriptor base programming, flow-control-aware RX/TX operating modes, register dump, hardware feature decode from `DMA_HW_FEATURE`, and RX watchdog programming.
- Integration role is to supply the generic driver with a feature-rich but pre-DWMAC4 DMA model using `DMA_CHAN_*` macros from `dwmac_dma.h`. Risks/study notes: RX flow control is only enabled for FIFO sizes `>= 4096`; capability extraction assumes nonzero `DMA_HW_FEATURE`; logging in `dwmac1000_dma_axi()` is unconditional `pr_info()`.
