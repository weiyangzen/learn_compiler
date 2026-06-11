# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.c`
- Modern DMA backend for DWMAC4/4.10: AXI/system-bus tuning, per-channel RX/TX/base/ring init, dumps, RX watchdog, MTL RX/TX operation-mode programming, hardware feature discovery, TSO/SPH/TBS enablement, queue mode selection, and buffer-size programming.
- Integration combines DMA register programming with MTL queue state, using optional `dwmac4_addrs` indirection everywhere and exporting both `dwmac4_dma_ops` and `dwmac410_dma_ops`. Risks/study notes: `DMA_CHANNEL_NB_MAX` in the companion header limits dumps to one channel despite comments describing up to eight; `enable_tbs()` writes global `DMA_TBS_CTRL` as a side effect of per-channel enable.
