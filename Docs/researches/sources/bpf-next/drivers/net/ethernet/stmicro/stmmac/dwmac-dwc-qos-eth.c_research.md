# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-dwc-qos-eth.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-dwc-qos-eth.c`
Purpose: glue driver for Synopsys DWC QoS/GMAC4 platforms, with special handling for Tegra EQOS and a generic QoS path. Important symbols: `dwc_eth_dwmac_config_dt()` populates AXI and core settings; Tegra-specific `tegra_eqos_fix_speed()` performs pad calibration during 100/1000 Mb/s changes; `dwc_eth_dwmac_probe()` assembles resources, enables all clocks, runs subdriver probe hooks, then calls `stmmac_dvr_probe()`. Dependencies/integration: sits on top of stmmac core/platform DT parsing, uses bulk clocks, GPIO reset, reset controllers, and vendor match-data (`dwc_qos_data`, `tegra_eqos_data`, `fsd_eqos_data`). Risks/study notes: Tegra calibration explicitly locks the MDIO bus and polls short timeouts; QoS DT parsing subtracts one from request-count properties to preserve historical behavior, which is easy to misread if debugging register values.
