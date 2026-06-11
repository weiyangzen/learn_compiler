# Research: sources/bpf-next/include/linux/phy/phy-mipi-dphy.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/phy-mipi-dphy.h`
- Purpose: detailed configuration structure and helper declarations for MIPI D-PHY timing.
- Important symbols/config: `struct phy_configure_opts_mipi_dphy` contains nearly all D-PHY timing knobs (`clk_*`, `hs_*`, `ta_*`, `wakeup`, clock rates, lanes); helper APIs `phy_mipi_dphy_get_default_config*()` and `phy_mipi_dphy_config_validate()`.
- Dependencies/integration: this is the timing contract used by generic PHY consumers/providers for `PHY_MODE_MIPI_DPHY`.
- Risks: many fields have spec-derived min/max relationships rather than independent ranges, so validation matters. Units vary between ps, us, UI, Hz, and lane counts, making caller mistakes easy.
- Study notes: this header is unusually self-documenting; the comments encode the important spec constraints even without implementation.
