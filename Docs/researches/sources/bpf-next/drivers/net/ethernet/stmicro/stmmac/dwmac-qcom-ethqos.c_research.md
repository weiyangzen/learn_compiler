# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-qcom-ethqos.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-qcom-ethqos.c`
- Purpose: Qualcomm ETHQOS wrapper driver with per-EMAC-version power-on register tables, RGMII DLL/macro programming, optional SGMII/2500Base-X serdes coordination, dynamic link-clock rate changes, and custom DWMAC4 address maps for newer blocks.
- Integration/risk: depends on named `rgmii` resource, `rgmii`/`phyaux` link clock, optional `serdes` PHY, DT PHY mode, and version-specific match data; probe selects `fix_mac_speed` path, clock management hooks, debug dump hook, PTP ref-clock tuning, optional TSO/TBS, and serdes callbacks. Main risks are opaque magic register sequences, many poll timeouts that only log and continue, and interface toggles that reset MAC-side state.
