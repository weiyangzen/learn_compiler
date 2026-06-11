# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r40.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r40.c`
- Purpose: large CCU driver for R40, including main PLLs, SATA-related clocks, many bus/module clocks, resets, probe-time policy writes, and a restricted regmap for GMAC.
- Important symbols/configuration: `pll_periph0_sata_clk`, `pll_sata_clk`/`pll_sata_out_clk`, forced MIPI mode and OHCI parent selection, `osc12M_clk`, extensive bus/module inventories, `sun8i_r40_ccu_regmap_config`, and `SUN8I_R40_SYS_32K_CLK_REG` key write.
- Dependencies: sunxi-ng helpers, Linux regmap, and `ccu-sun8i-r40.h`.
- Integration role: probe does several hardware coercions, publishes a restricted regmap so the GMAC driver can touch only `SUN8I_R40_GMAC_CFG_REG`, registers the CCU, and installs CPU PLL/mux notifiers.
- Risks: many comments flag unsupported hardware constraints in PLL formulas; probe writes policy values into USB clocking and SYS-32K source selection; exported regmap intentionally hides all but one register, so dependent drivers must fit that contract.
- Study notes: this is one of the more operationally complex CCU files because it mixes clock provider setup with cross-driver register sharing and board-policy-like defaults.
