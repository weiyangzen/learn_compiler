# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac_dma.h

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac_dma.h`
- Common pre-DWMAC4 DMA register header: legacy CSR offsets, interrupt/status masks, single-base plus channelized address macros, AXI bus-mode fields, hardware-feature register offset, register-count constants, and prototypes for generic DMA helpers in `dwmac_lib.c`.
- Integration role is shared by `dwmac100_dma.c`, `dwmac1000_dma.c`, and `dwmac_lib.c`. Study note: this header mixes true legacy single-engine registers with channelized aliases, which is why both older and GMAC-era DMA backends can share the same helper layer.
