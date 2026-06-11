# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-visconti.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-visconti.c`
- Toshiba Visconti glue controlling a SoC-specific Ethernet clock/reset mux block through `REG_ETHER_CONTROL` and `REG_ETHER_CLOCK_SEL`; `visconti_eth_set_clk_tx_rate()` reprograms internal clock routing differently for RGMII, RMII, and MII/GMII.
- Probe wires `set_clk_tx_rate`, enables a `phy_ref_clk`, initializes hardware interface selection via `stmmac_get_phy_intf_sel()`, sets `plat_dat->dma_cfg->aal = 1`, then calls `stmmac_dvr_probe()`. Risks/study notes: `visconti_eth_init_hw()` return value is ignored; `visconti_eth_clock_remove()` disables `priv->plat->stmmac_clk` even though this file did not acquire it, so clock ownership is tightly coupled to generic stmmac behavior.
