# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sun8i.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sun8i.c`
- Allwinner sun8i/sun50i glue for `stmmac`: defines SoC variants (`emac_variant_*`), Sunxi-private state (`sunxi_priv_data`), full custom `stmmac_dma_ops`/`stmmac_ops`, syscon/regmap programming for PHY mode and RX/TX delay, optional internal PHY power/reset, and MDIO mux switching between internal/external PHY.
- Integration is probe-time heavy: `sun8i_dwmac_probe()` builds `plat_stmmacenet_data`, sets `STMMAC_FLAG_HAS_SUN8I`, then relies on runtime PM and `stmmac_pltfr_probe()`. Risks/study notes: `sun8i_dwmac_dma_interrupt()` reports RX timeout/overflow via `tx_hard_error`; `dump_regs()` skips `0x32` even though the loop is 4-byte aligned; many `regmap_field_write()` calls ignore return codes; MDIO mux changes require MAC reset to latch syscon state.
