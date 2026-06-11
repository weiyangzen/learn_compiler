# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-imx.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-imx.c`
Purpose: NXP i.MX8/i.MX9 glue for EQOS/DWMAC, handling interface-mode syscon programming, clocks, special reset/speed sequencing, and SoC-specific capability flags. Important symbols: `struct imx_dwmac_ops` abstracts per-SoC behavior; `imx8mp_set_intf_mode`, `imx93_set_intf_mode`, `imx_dwmac_mx93_reset`, `imx93_dwmac_fix_speed`, and `imx_dwmac_parse_dt` drive most platform specialization. Dependencies/integration: plugs into stmmac platform data via `set_phy_intf_sel`, `clks_config`, optional `fix_soc_reset`, optional `fix_mac_speed`, and TX clock-rate hooks; uses `intf_mode` syscon phandle args and clocks `tx`/`mem`. Risks/study notes: the i.MX93 fixed-link speed workaround temporarily disables/re-enables the interface around `MAC_CTRL_REG` programming; SoC selection is by `of_match` data, not runtime register detection.
