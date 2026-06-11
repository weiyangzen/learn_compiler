# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson1.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson1.c`
- Purpose: Loongson-1 platform glue that mainly selects MAC instance and programs SYSCON mux/shutdown bits; `ls1b_dwmac_setup()` infers GMAC0/1 from MMIO base, and `ls1b_dwmac_syscon_init()` / `ls1c_dwmac_syscon_init()` switch pinmux and PHY interface mode before core probe.
- Integration/risk: depends on `loongson,ls1-syscon` syscon and DT `phy_interface`; integration is minimal because probe just fills `plat_dat->init` and forwards to `devm_stmmac_pltfr_probe()`. Risk is brittle MAC identification by fixed base address and very narrow PHY-mode support (`RGMII_ID`/`MII` on LS1B, GMII/MII or RMII selector on LS1C).
