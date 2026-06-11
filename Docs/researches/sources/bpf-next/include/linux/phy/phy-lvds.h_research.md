# Research: sources/bpf-next/include/linux/phy/phy-lvds.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/phy-lvds.h`
- Purpose: LVDS PHY configuration payload.
- Important symbols/config: `struct phy_configure_opts_lvds` with `bits_per_lane_and_dclk_cycle`, `differential_clk_rate`, `lanes`, and `is_slave`.
- Dependencies/integration: passed through generic PHY configure/validate hooks for LVDS-capable providers.
- Risks/study notes: `is_slave` encodes dual-link topology semantics; that matters for master/slave pairing and lane interpretation.
