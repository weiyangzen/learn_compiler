# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sti.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sti.c`
- Purpose: STMicroelectronics STiH4xx glue that selects PHY interface and TX retime source in syscon, with runtime retime adjustments in `stih4xx_fix_retime_src()` based on interface, speed, external PHY clock presence, and optional `st,tx-retime-src`.
- Integration/risk: depends on `st,syscon`, optional `st,ext-phyclk`, optional `st,gmac_en`, optional `st,tx-retime-src`, and `sti-ethclk`; probe installs `set_phy_intf_sel`, `fix_mac_speed`, and simple clock init/exit hooks. Study note: retime-source policy is the core of this file; most risk comes from undocumented board clock topology mismatches rather than algorithmic complexity.
