# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-nuvoton.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-nuvoton.c`
- Purpose: Nuvoton glue that programs RMII-vs-RGMII mode and per-path internal delays through a syscon-selected MISCR register; `nvt_gmac_get_delay()` maps 0..2000 ps into a 4-bit field.
- Integration/risk: depends on `nuvoton,sys` phandle args returning both regmap and MAC id, plus optional `rx-internal-delay-ps` / `tx-internal-delay-ps`; probe only installs `set_phy_intf_sel` and forwards to stmmac. Risk is narrow interface coverage (`RGMII`/`RMII` only) and coarse delay quantization/truncation.
