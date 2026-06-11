# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-tegra.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-tegra.c`
- NVIDIA Tegra234 MGBE glue for an XGMAC-based design: owns bulk clocks, MAC/PCS resets, IOMMU stream ID programming, wrapper/XPCS register windows, suspend/resume hooks, and explicit SERDES bring-up/tear-down (`mgbe_uphy_lane_bringup_serdes_*`) using polling over wrapper bits.
- Integration is with `stmmac_dvr_probe()` rather than the simple platform wrapper: probe prepares clocks/resets/XPCS state, sets `DWMAC_CORE_XGMAC`, TSO, PMT, custom MDIO reset needs, large FIFOs, and `STMMAC_FLAG_SERDES_UP_AFTER_PHY_LINKUP`. Risks/study notes: resume has partial cleanup on error paths; clock name fallback for legacy `ptp-ref` is device-tree compatibility logic worth remembering.
