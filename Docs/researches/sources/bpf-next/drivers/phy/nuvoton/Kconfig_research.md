# Research: sources/bpf-next/drivers/phy/nuvoton/Kconfig

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/nuvoton/Kconfig`
Kconfig for one Nuvoton USB PHY driver:
- `PHY_MA35_USB`: Nuvoton MA35 USB2 PHY.
- Depends on `ARCH_MA35 || COMPILE_TEST` and `OF`.
- Selects `GENERIC_PHY`.

This is a simple SoC-local USB PHY option with DT requirement and compile-test allowance.
