# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100.h

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100.h`
- Header for the 10/100 DWMAC generation: defines legacy MAC CSR offsets (`MAC_CONTROL`, `MAC_MII_ADDR`, hash/VLAN/flow-control regs), DMA bus/threshold constants, and missed-frame counter bitfields used by the old MAC/DMA implementations.
- Integration role is ABI-like: `dwmac100_core.c` and `dwmac100_dma.c` consume these offsets/masks, and the exported `dwmac100_dma_ops` symbol binds the DMA backend. Study note: this generation exposes much smaller feature surface than GMAC/GMAC4 and lacks newer per-channel abstractions.
