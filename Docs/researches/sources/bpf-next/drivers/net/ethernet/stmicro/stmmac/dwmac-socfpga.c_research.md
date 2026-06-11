# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-socfpga.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-socfpga.c`
- Purpose: SoCFPGA/Agilex glue with sysmgr-based PHY mode switching, optional EMAC splitter and GMII-to-SGMII adapter control, Lynx PCS/MMIO-MDIO plumbing, and Agilex5 cross-timestamp support sourced from an external SMTG block over MDIO.
- Integration/risk: depends on `altr,sysmgr-syscon` tuple, optional `altr,emac-splitter`, optional `altr,gmii-to-sgmii-converter`, reset controls, and optional `altr,f2h_ptp_ref_clk`; probe stores `fix_mac_speed`, `init`, PCS hooks, and variant-specific `setup_plat_dat()`. Risks are reset-sensitive PHY-mode writes, phymode being rewritten to GMII when splitter hardware is present, and complex timestamp logic that shares aux snapshot machinery with external snapshot support.
