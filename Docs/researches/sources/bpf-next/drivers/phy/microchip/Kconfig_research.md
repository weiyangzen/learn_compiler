# Research: sources/bpf-next/drivers/phy/microchip/Kconfig

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/microchip/Kconfig`
Purpose: Kconfig entries for Microchip PHY drivers under `drivers/phy/microchip`.

Important symbols/configuration:
- `PHY_SPARX5_SERDES`: tristate, selects `GENERIC_PHY`, depends on Sparx5/LAN969X-related platforms, OF, and IOMEM.
- `PHY_LAN966X_SERDES`: tristate, selects `GENERIC_PHY`, depends on LAN966X SoC/PCI support, OF, and `MFD_SYSCON`.

Dependencies:
- Build-time feature gating only; no runtime code here.

Integration role:
- Controls whether the Microchip SerDes PHY providers are built and linked.

Risks:
- `PHY_LAN966X_SERDES` depends on `MFD_SYSCON`, matching its syscon-backed mux model.
- No explicit dependency on clocks/resets because those are handled by the drivers or platform support.

Study notes:
- Useful for scoping platform expectations: Sparx5 and LAN966X are treated as separate provider families.
