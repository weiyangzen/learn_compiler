# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100_dma.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100_dma.c`
- Legacy DMA backend for the 10/100 core: programs bus mode/PBL, descriptor base addresses, TX threshold mode, register dumping, and missed-frame diagnostics via `DMA_MISSED_FRAME_CTR`.
- Integration uses the common helpers from `dwmac_lib.c` for start/stop/IRQ handling and exports `dwmac100_dma_ops`. Risks/study notes: there is no RX cut-through/store-and-forward tuning callback here, and TX threshold logic only handles coarse `32/64/128` cases.
