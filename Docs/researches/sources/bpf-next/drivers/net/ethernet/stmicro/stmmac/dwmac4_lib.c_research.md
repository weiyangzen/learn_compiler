# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_lib.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_lib.c`
- Shared DWMAC4 DMA/MAC helper library: reset via `DMA_BUS_MODE_SFT_RESET`, tail-pointer/ring-length programming, DMA start/stop, IRQ enable/disable, channel interrupt decoding, and DWMAC4-specific MAC-address programming and MAC RX/TX enable control.
- Integration is low-level plumbing used by `dwmac4_dma_ops` and modern MAC ops (`stmmac_dwmac4_set_mac_addr()`, `stmmac_dwmac4_set_mac()`). Risks/study notes: DMA start helpers also force `GMAC_CONFIG_TE/RE`; stop helpers only stop DMA, so full MAC disable is left to higher layers.
