# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-ingenic.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-ingenic.c`
Purpose: Ingenic SoC glue layer that programs a shared MAC PHY control register for RMII/RGMII and optional per-board clock delays. Important symbols: `struct ingenic_soc_info` with `set_mode` callbacks per SoC generation, `ingenic_set_phy_intf_sel()`, and x2000-specific delay handling in `x2000_mac_set_mode()`. Dependencies/integration: consumes standard stmmac DT config, uses a `mode-reg` syscon regmap, and passes `set_phy_intf_sel` plus BSP private data into `devm_stmmac_pltfr_probe()`. Risks/study notes: only some SoCs support RGMII or delay programming; delay properties are validated in picoseconds but converted into register codes using fixed arithmetic, so boundary/rounding behavior matters for board tuning.
