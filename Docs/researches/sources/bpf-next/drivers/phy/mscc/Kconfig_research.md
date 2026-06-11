# Research: sources/bpf-next/drivers/phy/mscc/Kconfig

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/mscc/Kconfig`
Single Kconfig option:
- `PHY_OCELOT_SERDES`: Microsemi Ocelot SerDes PHY driver.
- Depends on `OF` and `MFD_SYSCON`, selects `GENERIC_PHY`.

This indicates the driver is DT-driven and expects register access through a syscon/regmap-backed HSIO block.
