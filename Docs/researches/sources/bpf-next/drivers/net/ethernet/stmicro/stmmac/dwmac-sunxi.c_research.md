# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sunxi.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sunxi.c`
- Older sun7i/A20 glue: `sunxi_priv_data` only tracks PHY interface, TX clock, and optional PHY regulator; `sun7i_gmac_init()/exit()` switch TX clocking between `125MHz` GMII/RGMII and `25MHz` MII, and `sun7i_set_clk_tx_rate()` updates the clock on speed changes.
- Integration surface is minimal: probe fills `plat_dat->core_type = DWMAC_CORE_GMAC`, installs init/exit and `set_clk_tx_rate`, then hands off to `devm_stmmac_pltfr_probe()`. Risks/study notes: `clk_set_rate()` and `clk_prepare_enable()` return values are mostly unchecked in the RGMII path, so clock-programming failures can be silent.
