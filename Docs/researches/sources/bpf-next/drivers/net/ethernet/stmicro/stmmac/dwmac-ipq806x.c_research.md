# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-ipq806x.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-ipq806x.c`
- Purpose: Qualcomm IPQ806x platform glue for `stmmac`; `struct ipq806x_gmac` tracks NSS/QSGMII regmaps, GMAC id, core clock, and `phy_mode`. Key paths are DT parsing in `ipq806x_gmac_of_parse()`, speed/divider programming in `ipq806x_gmac_set_speed()`, and SGMII/QSGMII tuning via `ipq806x_gmac_configure_qsgmii_params()` and `..._pcs_speed()`.
- Integration/risk: depends on DT `qcom,id`, `qcom,nss-common`, `qcom,qsgmii-csr`, fixed-link speed, and `stmmaceth` clock; probe wires `set_clk_tx_rate`, FIFO sizes, and `DWMAC_CORE_GMAC` into `plat_dat`. Risks are heavy magic register programming, only RGMII/SGMII support, ignored `clk_set_rate()`/`regmap_*()` return values, and mandatory QSGMII syscon even if only some modes need it.
