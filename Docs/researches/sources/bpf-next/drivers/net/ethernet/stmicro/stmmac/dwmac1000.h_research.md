# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000.h

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000.h`
- Header for the GMAC 10/100/1000 generation: declares MAC register layout, interrupt masks, PMT/EEE/PTP offsets, address register formulas, frame-filter and debug bits, plus DMA bus/operation-mode masks and flow-control thresholds.
- It is the contract for `dwmac1000_core.c` and `dwmac1000_dma.c`; notable symbols are `GMAC_INT_DEFAULT_MASK`, `GMAC_PCS_BASE`, `GMAC_RGSMIIIS`, and the extensive FIFO/threshold encodings. Study note: many later core behaviors still mirror patterns first defined here.
